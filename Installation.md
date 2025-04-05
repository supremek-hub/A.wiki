# 🛠️ Installation Guide

This guide walks you through setting up the **Auto Cybersecurity Scanner** on your local machine. It's lightweight, dependency-free (except for standard libraries and optional scanning tools), and works out-of-the-box on Windows/Linux.

---

## ✅ Requirements

| Requirement      | Version             |
|------------------|---------------------|
| Python           | 3.10+ (3.11+ Recommended) |
| OS               | Windows / Linux     |
| RAM              | 4 GB Minimum        |
| Admin Privileges | Required (For scanning permissions) |

---

## 📦 Step-by-Step Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/auto-cybersecurity-scanner.git
cd auto-cybersecurity-scanner

2️⃣ Create Virtual Environment (Optional but Recommended)
bash
Copy
Edit
python -m venv venv
venv\Scripts\activate    # On Windows
source venv/bin/activate # On Linux
3️⃣ Install Required Libraries
bash
Copy
Edit
pip install -r requirements.txt
If requirements.txt is not available, the base requirements are:

bash
Copy
Edit
pip install psutil
4️⃣ Run the GUI Scanner
bash
Copy
Edit
python auto_cybersecurity_scanner.py
You’ll see a tabbed interface with Devices, Open Ports, and Summary output.

⚠️ Windows Permissions
You may need to Run as Administrator to get full access to scanning network interfaces.

Some firewalls or antivirus software might block port scans. Whitelist the script if needed.

🧪 First-Time Run Checklist
✅ Internet/Wi-Fi connected ✅

✅ Python installed and verified ✅

✅ Administrator mode (if issues) ✅

✅ No port conflicts or firewall blocks ✅

🔄 Optional Enhancements (For Advanced Users)
Add nmap integration for deep scanning.

Enable saving logs to file.

Add auto-update mechanism using git pull.