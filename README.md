# Task 10 – Full Network Security Assessment

## 📌 Overview

This project demonstrates a basic full network security assessment of an intentionally vulnerable local DVWA application using Nmap, Wireshark, and Nikto.

The assessment was performed in a controlled local laboratory environment for educational purposes.

## 🎯 Objectives

- Perform basic service and port assessment using Nmap.
- Capture and analyze network traffic using Wireshark.
- Scan the local web server using Nikto.
- Identify potential security misconfigurations.
- Document security findings and recommendations.
- Understand the workflow of a basic security assessment.

## 🛠️ Tools Used

- Nmap
- Wireshark
- Nikto
- DVWA
- Kali Linux
- Docker
- Web Browser

## 🌐 Target

```text
http://127.0.0.1:8080

The testing was performed only against the locally hosted DVWA application.

🔍 Assessment Methodology
1. Nmap – Service Assessment

Nmap was used to check the local DVWA web service running on port 8080.

Command used:

sudo nmap -sV -p 8080 127.0.0.1

This helped identify the availability and service information of the local web application.

2. Wireshark – Packet Analysis

Wireshark was used to capture and analyze network traffic generated during normal activity.

The following display filter was used for DNS traffic:

dns

This helped identify and examine DNS-related packets.

3. Nikto – Web Server Assessment

Nikto was used to scan the local DVWA web server.

Command used:

nikto -h http://127.0.0.1:8080

The scan identified several potential security configuration issues.

📊 Key Findings

The Nikto scan reported:

Missing HttpOnly flag on cookies.
Missing Content-Security-Policy header.
Missing Referrer-Policy header.
Missing Permissions-Policy header.
Missing Strict-Transport-Security header.
Missing X-Content-Type-Options header.
Outdated Apache version detected.
Directory indexing found in /config/.
Directory indexing found in /docs/.
Possible configuration information exposure.
Apache default file detected.
Login/admin section detected.
🛡️ Security Recommendations
Keep web server software updated.
Configure secure cookie attributes.
Implement appropriate HTTP security headers.
Disable unnecessary directory indexing.
Restrict access to configuration files.
Remove unnecessary default server files.
Protect administrative interfaces.
Perform regular vulnerability assessments.
📸 Screenshots
SS-01 – Nmap Scan

SS-02 – Wireshark Packet Capture

SS-03 – Nikto Scan

SS-04 – Final Security Assessment

📚 Learning Outcomes

This practical helped me understand:

Basic service discovery using Nmap.
Network packet capture using Wireshark.
Web server scanning using Nikto.
Identification of common security misconfigurations.
Documentation of security findings.
Combining multiple security tools in an assessment workflow.
✅ Result

The full network security assessment was successfully completed against the locally hosted DVWA application using Nmap, Wireshark, and Nikto.
