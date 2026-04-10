---
layout: post
title: "5 Nmap Flags Every CEH Candidate Must Know"
date: 2026-04-10
categories: [Cybersecurity, Certification]
tags: #Nmap, #CEH, #Networking
---

As I prepare for my **Certified Ethical Hacker (CEH)** exam, I've realized that Nmap isn't just a tool—it's a core competency. If you can't interpret Nmap flags and outputs, you're leaving points on the table.

Here are the five flags that appear most frequently in exam scenarios.

### 1. The Stealth Scan (`-sS`)
The **TCP SYN scan** is the gold standard for speed and stealth. Sending an `RST` (reset) packet before the three-way handshake completes often avoids triggering application-level logs.

```bash
nmap -sS <target_ip>

### 2. Service Version Detection (-sV)
Knowing a port is open is step one. Knowing exactly what is running is step two. This flag probes the port to identify the specific software version, which is critical for finding known CVEs.

### 3. OS Fingerprinting (-O)
Nmap analyzes subtle differences in how different Operating Systems handle network packets. This allows us to identify if we are hitting a Windows Server, a Linux box, or a Cisco router.

### 4. Timing Templates (-T0 through -T5)
In a real engagement (and on the exam), you must balance speed with noise.

T0/T1: Use these for IDS Evasion.

T4: The "sweet spot" for lab environments and exams.

### 5. UDP Scanning (-sU)
Many critical vulnerabilities reside in UDP-based services such as SNMP and DNS. Because UDP doesn't return a response when a port is open, these scans take longer and require closer attention.

Summary Checklist

-sS     SYN ScanStealthy Discovery
-sV     Versioning Vulnerability Research
-O      OS DetectionTarget Profiling
-T      TimingIDS Evasion / Speed
-sU     UDP ScanNon-TCP Services

test test test test