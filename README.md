# DNS over HTTPS (DoH) vs DNS over TLS (DoT): Performance and Privacy Analysis

## Overview
The Domain Name System (DNS) traditionally operates over plaintext UDP (Do53), making user queries vulnerable to eavesdropping, tracking, and manipulation. To address these privacy concerns, encrypted alternatives such as **DNS-over-TLS (DoT)** and **DNS-over-HTTPS (DoH)** have been proposed.

This project presents a **systematic experimental comparison** of **Do53, DoT, and DoH**, analyzing their trade-offs in terms of **performance, reliability, bandwidth overhead, and privacy** using a fully controlled custom testbed.

---

## Objectives
- Compare **latency and throughput** of Do53, DoT, and DoH
- Quantify **protocol overhead** introduced by encryption and encapsulation
- Evaluate **reliability under lossy network conditions**
- Analyze **privacy guarantees** against man-in-the-middle (MITM) attacks

---

## Key Contributions
- Implemented **custom DNS clients and servers** supporting Do53, DoT, and DoH
- Simulated **TLS 1.2 handshakes** and encrypted DNS exchanges for DoT and DoH
- Built an **isolated DNS routing pipeline** using a SOCKS proxy to prevent system DNS leakage
- Conducted large-scale measurements on **Top-50 and Bottom-50 websites** (Tranco ranking)
- Performed **packet-level privacy analysis** using Wireshark and active interception

---

## Experimental Setup
- **Client:** Firefox browser routed via local SOCKS5 proxy  
- **Protocols:**  
  - Do53 (UDP / port 53)  
  - DoT (TCP + TLS / port 853)  
  - DoH (HTTPS / port 443)  
- **Resolver:** Custom iterative DNS resolver  
- **Environment:** Multi-machine local testbed with a controlled interception node  
- **Tools:** Python 3.10+, dnslib, Selenium WebDriver, Wireshark, iperf  

---

## Performance Evaluation
The following metrics were measured:
- DNS response time (RTT)
- TCP and TLS handshake latency
- Query resolution time
- Bytes sent and received per query
- Browser-level page load latency

### Key Findings
- **Do53** is the fastest due to minimal protocol overhead
- **DoT** introduces moderate latency but benefits from TCP reliability
- **DoH** incurs the highest overhead due to HTTP encapsulation
- In lossy conditions, **DoT and DoH reduce query failures** compared to Do53
- Overall latency trend: **DNS < DoT < DoH**

---

## Privacy Analysis
A man-in-the-middle adversary was placed between the client and resolver.

- **Do53:** DNS queries and responses fully visible in plaintext
- **DoT:** Queries encrypted inside TLS Application Data; domains not observable
- **DoH:** DNS traffic indistinguishable from standard HTTPS traffic

All decryption attempts failed without session keys, confirming strong privacy guarantees for DoT and DoH.

---

## Repository Structure

```text
.
├── Analysis/                                # Aggregated results and final analysis
│   ├── Plot images/                         # Final plots and figures used in the report
│   │   ├── 1_latency_boxplot.png             # Latency distribution comparison
│   │   ├── 2_bandwidth_bar.png               # Bandwidth usage across protocols
│   │   ├── 3_success_rate.png                # Query success rate comparison
│   │   ├── 6_latency_cdf.png                 # CDF of DNS response times
│   │   ├── Average total data.jpeg           # Average total bytes exchanged
│   │   ├── Handshake breakdown.jpeg          # TCP/TLS handshake time breakdown
│   │   ├── Time Metrics.jpeg                 # Time spent in different DNS stages
│   │   ├── Tradeoff.jpeg                     # Performance vs privacy trade-off
│   │   ├── avg_bandwidth_kbps.png             # Average bandwidth per query
│   │   └── summary_stats.csv                 # Summary statistics used in plots
│   ├── do53_log_top50.json                   # Raw DNS logs for Do53 (Top 50 sites)
│   ├── do53_log_top30003050.json             # Raw DNS logs for Do53 (Bottom 50 sites)
│   ├── dot_log_top50.json                    # Raw DNS logs for DoT (Top 50 sites)
│   ├── dot_log_top30003050.json              # Raw DNS logs for DoT (Bottom 50 sites)
│   ├── doh_log_top50.json                    # Raw DNS logs for DoH (Top 50 sites)
│   ├── doh_log_top30003050.json              # Raw DNS logs for DoH (Bottom 50 sites)
│   └── plot_code.ipynb                       # Notebook for aggregation and plotting
│
├── Baseline/                                # Baseline DNS experiments
│   ├── Do53/                                # Plain DNS (UDP) experiment code & stats
│   ├── DoT/                                 # DNS-over-TLS experiment code & stats
│   ├── DoH/                                 # DNS-over-HTTPS experiment code & stats
│   ├── top50.txt                            # Tranco Top 50 domains list
│   └── top30003050.txt                      # Tranco Bottom 50 domains list
│
├── Browser_Page_Load_Testing/               # Browser-level latency experiments
│   ├── UDP_dns_server.py                    # Custom DNS-over-UDP server
│   ├── TLS_dns_server.py                    # Custom DNS-over-TLS server
│   ├── HTTPS_dns_server.py                  # Custom DNS-over-HTTPS server
│   ├── UDP_listen_forward.py                # UDP DNS forwarder
│   ├── TLS_listen_forward.py                # TLS DNS forwarder
│   ├── HTTPS_listen_forward.py              # HTTPS DNS forwarder
│   ├── local_socks5_proxy.py                # SOCKS5 proxy to isolate DNS routing
│   ├── Selenium/                            # Firefox + Selenium page load analysis
│   │   ├── Analysis.ipynb                   # Page load timing analysis
│   │   ├── firefox_nav_resource_metrics.py  # Firefox navigation timing extractor
│   │   ├── DNS_nav_resource_metrics.csv     # Page load metrics (Do53)
│   │   ├── DOT_nav_resource_metrics.csv     # Page load metrics (DoT)
│   │   ├── DOH_nav_resource_metrics.csv     # Page load metrics (DoH)
│   │   └── urls.txt                         # URLs used for page load testing
│   ├── ca.crt.pem                           # CA certificate for TLS
│   ├── ca.key.pem                           # CA private key
│   ├── server.crt.pem                       # Server certificate
│   └── server.key.pem                       # Server private key
│
├── do53_client.py                           # DNS-over-UDP client
├── do53_server.py                           # DNS-over-UDP resolver
├── dot_client.py                            # DNS-over-TLS client
├── dot_server.py                            # DNS-over-TLS resolver
├── doh_client.py                            # DNS-over-HTTPS client
├── doh_server.py                            # DNS-over-HTTPS resolver
│
├── CA.py                                    # Certificate Authority generation utility
├── plot.py                                  # Standalone plotting script
├── Report.pdf                               # Full technical report
├── Slides.pdf                               # Project presentation slides
├── ca.crt.pem                               # Root CA certificate (global)
├── ca.key.pem                               # Root CA private key
├── server.crt.pem                           # TLS server certificate
└── server.key.pem                           # TLS server private key
```





## Results Summary
- Encrypted DNS protocols introduce measurable latency and bandwidth overhead
- DoH provides the **strongest privacy**, fully concealing DNS contents
- DoT offers a **balanced trade-off** between performance and security
- Do53 remains fastest but provides **no privacy guarantees**

---

## References
- RFC 7858 — DNS over TLS  
- RFC 8484 — DNS over HTTPS  
- Hounsel et al., *Comparing the Effects of DNS, DoT, and DoH on Web Performance*

---
