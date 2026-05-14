# 📦 Adobe Experience Platform → SFTP Destination (Detailed Setup Guide)

## 🚀 Overview

This guide provides a **detailed, step-by-step walkthrough** for:

- ✅ Setting up an **SFTP destination in Adobe Experience Platform (AEP)**
- ✅ Configuring a **local SFTP server (Rebex Tiny SFTP Server)** *(one approach)*
- ✅ Exposing the server using **ngrok (TCP tunneling)**
- ✅ Exporting **dataset data from AEP to SFTP**

👉 **Primary focus:** AEP SFTP destination setup  
👉 **Secondary:** Local SFTP setup (extendable with other methods later)

---

## 🧩 Architecture

```
AEP → SFTP Destination → ngrok Tunnel → Local SFTP Server → Local Storage
```

---

# 📍 SECTION 1: SFTP SERVER SETUP (Rebex - Local Method)

> ⚠️ This is **one way** to create an SFTP server. You can replace this later with AWS SFTP, Azure, etc.

---

## 🖥️ Step 1: Download and Run

- Download: https://www.rebex.net/tiny-sftp-server/
- Extract ZIP
- Run:

```
TinySftpServer.exe
```

📸 **Screenshot Placeholder:**  
`[Add screenshot: Rebex UI launch screen]`

---

## 👤 Step 2: Create User

Go to **Users → Add New User**

| Field | Value |
|------|------|
| Username | testuser |
| Password | test123 |
| Home Directory | C:\\SFTP\\data |

Create directory manually:
```
C:\SFTP\data
```

📸 **Screenshot Placeholder:**  
`[Add screenshot: User creation screen]`

---

## ▶️ Step 3: Start Server

- Click **Start Server**
- Ensure:
  - Port = 22
  - Protocol = SFTP

📸 **Screenshot Placeholder:**  
`[Add screenshot: Server running status]`

---

## ✅ Step 4: Test Locally

```
sftp testuser@localhost
```

---

# 🌐 SECTION 2: EXPOSE SFTP USING NGROK

---

## 🔑 Step 1: Setup ngrok

```
ngrok config add-authtoken YOUR_TOKEN
```

---

## ▶️ Step 2: Start Tunnel

```
ngrok tcp 22
```

Example output:
```
tcp://2.tcp.ngrok.io:17845
```

📸 **Screenshot Placeholder:**  
`[Add screenshot: ngrok terminal output]`

---

## ✅ Step 3: Capture Details

| Field | Value |
|------|------|
| Host | 2.tcp.ngrok.io |
| Port | 17845 |

---

## 🧪 Step 4: Test Connection

```
sftp -P 17845 testuser@2.tcp.ngrok.io
```

---

# 📊 SECTION 3: AEP SFTP DESTINATION SETUP (MAIN FOCUS)

---

## 📍 Step 1: Navigate to Destinations

In **Adobe Experience Platform UI:**

```
Destinations → Catalog → Cloud Storage → SFTP
```

📸 **Screenshot Placeholder:**  
`[Add screenshot: AEP Destinations Catalog]`

---

## ➕ Step 2: Create New Destination

Click:
```
Configure
```

---

## 🔐 Step 3: Connection Configuration

Enter the following:

| Field | Value |
|------|------|
| Host | 2.tcp.ngrok.io |
| Port | 17845 |
| Username | testuser |
| Password | test123 |
| Folder Path | Adobe Exports |
| Auth Type | Password |

📸 **Screenshot Placeholder:**  
`[Add screenshot: Connection details form]`

---

## ✅ Step 4: Test Connection

- Click **Test Connection**
- Status should show **Success**

📸 **Screenshot Placeholder:**  
`[Add screenshot: Connection success message]`

---

## 💾 Step 5: Save Destination

- Click **Save**

---

# 📦 SECTION 4: DATASET ACTIVATION (EXPORT DATA)

---

## 📍 Step 1: Start Activation Workflow

```
Destinations → Browse → Your SFTP Destination → Activate
```

📸 **Screenshot Placeholder:**  
`[Add screenshot: Activate button]`

---

## 📊 Step 2: Select Data Type

Choose:
```
Datasets
```

📸 **Screenshot Placeholder:**  
`[Add screenshot: Dataset selection screen]`

---

## 📂 Step 3: Select Dataset

- Choose required dataset (Profile/Event)

---

## ⚙️ Step 4: Configure Export Settings

### File Format

| Option | Recommendation |
|--------|--------------|
| Parquet | ✅ Best |
| JSON | Debug only |

### Export Type

- ✅ One-time (for full dataset export)

📸 **Screenshot Placeholder:**  
`[Add screenshot: Export settings]`

---

## 📝 Step 5: File Naming

Example:
```
aep_export_{timestamp}
```

---

## ✅ Step 6: Finish

- Click **Finish Activation**

---

# 📂 SECTION 5: VERIFY OUTPUT

Check local folder:

```
C:\SFTP\data
```

You should see:
- `.parquet`
- or `.json`

📸 **Screenshot Placeholder:**  
`[Add screenshot: exported files in folder]`

---

# ⚠️ IMPORTANT NOTES

- ngrok URL changes on restart
- Always update AEP destination if port changes
- Use **mobile hotspot** if corporate network blocks ngrok

---

# ✅ NEXT STEPS

You can extend this guide with:

- ➕ Other SFTP server setups (AWS, Azure, etc.)
- ➕ AEP Dataset Export via API (future section)

---

# 🏁 SUMMARY

| Component | Tool |
|----------|------|
| SFTP Server | Rebex |
| Tunnel | ngrok |
| Platform | Adobe Experience Platform |
| Format | Parquet |

---

✅ You now have a complete working pipeline: **AEP → SFTP → Local**
