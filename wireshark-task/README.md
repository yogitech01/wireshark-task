# Wireshark Packet Capture and Analysis

## Objective
To capture live network traffic, apply protocol filters, and identify various types of network communication using Wireshark.

---

## Tools Used
- **Wireshark** (Version: X.X.X)
- Operating System: Windows 11

---

## Steps Performed

### 1. Installed Wireshark
- Downloaded from [https://www.wireshark.org/download.html](https://www.wireshark.org/download.html).
- Installed with default settings, including Npcap for packet capturing.

### 2. Selected Active Network Interface
- Chose **Wi-Fi** interface (showing active packet activity graph).

### 3. Captured Live Traffic
- Started packet capture by clicking the **blue shark fin**.
- Generated network activity by:
  - Visiting websites
  - Running `ping google.com` in Command Prompt

### 4. Stopped Capture
- Stopped after ~1 minute using the **red square**.

### 5. Applied Protocol Filters
- Applied the following filters in Wireshark:
  - `http` → Displayed web requests and responses.
  - `dns` → Displayed domain name resolution queries.
  - `tcp` → Displayed general TCP packet exchanges.

### 6. Identified Protocols Found
- **Example protocols observed:**
  - HTTP – Web browsing traffic.
  - DNS – Domain name lookups.
  - TCP – General data transfer.
  - TLS – Encrypted web traffic.
  - [Add others you find]

### 7. Sample Packet Details
| No. | Source IP     | Destination IP | Protocol | Info |
|-----|---------------|----------------|----------|------|
| 1   | 192.168.0.184 | 142.250.183.78 | DNS      | Standard query for google.com |
| 2   | 192.168.0.184 | 142.250.183.78 | TCP      | SYN packet initiating connection |
| 3   | 192.168.0.184 | 142.250.183.78 | HTTP     | GET request for `/` |

### 8. Saved Capture File
- Saved capture as `network_capture.pcapng`.

---

## Conclusion
The Wireshark capture successfully recorded and filtered network traffic, allowing identification of multiple protocols and packet types. This demonstrates how packet analysis can reveal detailed information about network activity.

---

**Task Completed ✅**
