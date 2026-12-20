# Controlled Reconnaissance Lab
## Linux, Security Tools & Reconnaissance

**Participant:** P.Tamilarasi  
**Lab partner:** S. Madhusri  
**Module:** Linux, Security Tools & Reconnaissance — Codomax Digital Solutions  
**Lab period:** 15–19 December 2026

### Collaboration and evidence attribution

This documentation describes the practical exercises conducted jointly by P.Tamilarasi and S. Madhusri using a shared laptop and virtual lab environment. The screenshots and ZAP assessment PDF in this repository are shared lab evidence from that session; they are not evidence of a separately executed scan by P.Tamilarasi. The shared ZAP report has been renamed for this repository; its original contents and embedded source references remain unchanged (original filename: Madhusri_ZAP_Report.pdf). The shared evidence was assembled in [S. Madhusri's repository](https://github.com/Madhusri-07/Controlled-Reconnaissance-Lab) and is reused with her permission.

### 1. Aim and authorized scope

The practical exercises demonstrate Linux basics, DNS and WHOIS research, network enumeration, HTTP packet analysis, proxy-based request inspection and web security assessment. Active testing was confined to a local Python HTTP server at `127.0.0.1:8000`. Public registration and DNS information was examined using the reserved example domain `example.com`. No external systems were actively scanned.

### 2. Environment and tools

| Environment or tool | Lab function |
|---|---|
| Ubuntu 24.04 LTS (VMware Workstation) | Linux practice, Nmap, Wireshark and ZAP |
| Windows host | Burp Suite Community Edition |
| Python HTTP server | Local test service |
| Nmap | Host and service enumeration |
| Wireshark | Packet inspection |
| Burp Suite | HTTP proxy and Repeater |
| ZAP 2.17.1 | Web assessment and report generation |

Ubuntu and Windows used separate loopback-bound HTTP server instances.

### 3. Linux system fundamentals

The shared exercises covered user identity, filesystem organization, permission management, process monitoring, and basic system security.

| Exercise | Representative commands | Result or learning point |
|---|---|---|
| OS and working environment | `whoami`, `pwd`, `cat /etc/os-release` | Identified the account and Ubuntu version |
| File management | `mkdir`, `cd`, `touch`, `ls -l`, `cat` | Created and inspected files and directories |
| Access permissions | `chmod 600 notes.txt` | Restricted file access to owner read/write |
| Identity and groups | `id`, `groups`, `whoami` | Examined user and group membership |
| Process monitoring | `ps`, `top` | Inspected running processes |
| Local security review | `sudo ufw status`, `ss -tuln`, `ls -l /etc/passwd /etc/shadow` | Examined firewall status, listening sockets and access permissions |

UFW was observed to be inactive. This alone does not establish an exploitable vulnerability.

**Shared evidence:** [Linux environment](evidence/01-linux-environment.webp) · [Files and directories](evidence/02-files-directories.webp) · [Permissions](evidence/03-file-permissions.webp) · [Users and groups](evidence/04-users-groups.webp) · [Processes](evidence/05-process-monitoring.webp) · [Security basics](evidence/06-security-basics.webp)

### 4. Reconnaissance methodology

Passive reconnaissance collects information already available through public sources without directly probing a target. Active reconnaissance interacts with an authorized system to determine its behavior. DNS lookups may contact DNS infrastructure and therefore are not always entirely passive.

The lab examined public IPv4, IPv6 and name-server records alongside domain registration records:

```bash
dig example.com A +short
dig example.com AAAA +short
dig example.com NS +short
whois example.com
```

The lookup results demonstrated the difference between addressing records and domain registration information. Results may change over time.

**Shared evidence:** [DNS records](evidence/07-dns-lookup.webp) · [WHOIS](evidence/08-whois.webp)

### 5. Network enumeration

In the Ubuntu lab, a Python HTTP server was bound to loopback:

```bash
python3 -m http.server 8000 --bind 127.0.0.1 --directory lab-web
nmap -sn 127.0.0.1
nmap -sT -sV -p 8000 127.0.0.1
```

The server and scan commands were executed in separate terminal sessions when needed.

| Condition | Observed result |
|---|---|
| Host discovery | Local host up |
| Service stopped | TCP 8000 closed |
| Service running | TCP 8000 open; HTTP SimpleHTTPServer 0.6 (Python 3.12.3) |

Comparing the results illustrates how the listening state of a service affects port enumeration.

**Shared evidence:** [Server setup](evidence/09-local-http-server.webp) · [Closed port](evidence/10-nmap-closed.webp) · [Open port](evidence/11-nmap-open.webp)

### 6. Packet inspection with Wireshark

Loopback traffic was captured with `tcp port 8000` as the capture filter and `http` as the display filter. The shared capture showed readable request headers and responses with status codes 200, 404 and 304. These are normal HTTP status codes, not automatically vulnerabilities.

The recorded session contained 26,242 captured packets, 5,302 matching the display filter and no reported packet drops.

![Shared Wireshark capture](evidence/12-wireshark-http.webp)

### 7. HTTP inspection with Burp Suite

Burp Suite was used on the Windows host. Application control prevented its built-in browser from launching, and the default port 8080 was occupied. The lab used a loopback listener on port 8081 and sent HTTP traffic from curl to the separate local Python server.

The HTTP history showed two successful GET requests and the Repeater returned a 200 OK response. This demonstrated inspection and replay of an authorized local request.

**Shared evidence:** [Proxy HTTP history](evidence/13-burp-http-history.webp) · [Repeater](evidence/14-burp-repeater.webp)

### 8. Web security assessment with ZAP

ZAP 2.17.1 ran inside the Ubuntu VM against a separate loopback-bound Python HTTP server. The shared automated assessment identified four distinct alert types from passive scanning rules.

| Risk | Alert types |
|---|---:|
| High | 0 |
| Medium | 2 |
| Low | 2 |
| Informational | 0 |
| Total | 4 |

| Observation | Risk | Recommended action |
|---|---|---|
| Content Security Policy header not set | Medium | Configure an application-appropriate CSP |
| Missing anti-clickjacking header | Medium | Configure CSP frame-ancestors or appropriate X-Frame-Options |
| Server header exposes version information | Low | Minimize unnecessary version disclosure |
| Missing X-Content-Type-Options header | Low | Apply X-Content-Type-Options: nosniff |

These are configuration alerts, not confirmed exploitation. The report records diagnostic errors, warnings and network failures, which limit coverage. No high-risk alerts were reported; this does not prove that the service is secure. The recommendations were not applied or retested in this session.

![Shared ZAP assessment](evidence/16-zap-scan-results.webp)

**Shared evidence:** [Local ZAP server](evidence/15-zap-local-server.webp) · [Scan results](evidence/16-zap-scan-results.webp) · [Original shared ZAP report](P_Tamilarasi_ZAP_Report.pdf)

### 9. Lab challenges

- Ubuntu package installation and Java setup delayed ZAP setup.
- Windows application control blocked the Burp embedded browser and ZAP executable; Burp was used with a local HTTP client, and ZAP was run in Ubuntu.
- A port conflict required configuring the Burp listener on loopback port 8081.

### 10. Learning outcomes and conclusion

The joint lab illustrates the distinction between public-information reconnaissance, active local enumeration, network traffic observation and web application assessment. The tools provided complementary perspectives on the same controlled HTTP workflow. The key takeaways are to restrict testing to authorized targets, interpret tool output in context, document observations accurately and recommend appropriate corrective measures.

### References

- [Ubuntu documentation](https://documentation.ubuntu.com/)
- [Nmap reference](https://nmap.org/book/man.html)
- [Wireshark documentation](https://www.wireshark.org/docs/)
- [Burp Suite documentation](https://portswigger.net/burp/documentation)
- [ZAP documentation](https://www.zaproxy.org/docs/)
- [IANA example domains](https://www.iana.org/help/example-domains)
- [Original shared lab repository](https://github.com/Madhusri-07/Controlled-Reconnaissance-Lab)

### Repository contents

- `README.md` — documentation for P.Tamilarasi with shared-lab attribution.
- `evidence/` — 16 original screenshots from the jointly conducted session.
- `P_Tamilarasi_ZAP_Report.pdf` — unmodified original shared assessment report.

The material should be reviewed by P.Tamilarasi before submission. If the internship requires separately executed individual practicals, the shared evidence does not replace that requirement.
