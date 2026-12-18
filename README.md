# Foxit PDF Reader — Automated Deployment & Debloat

A lightweight, customizable PowerShell automation suite for silently installing, configuring, and debloating **Foxit PDF Reader** on Windows. Built for system administrators, power users, and automated deployment pipelines (Intune, SCCM, MDT).

## ✨ Features
* **Zero-Touch Installation:** Fully unattended silent deployment without bloatware or prompts.
* **Privacy & Debloat:** Disables telemetry, usage tracking, promotional banners, and clutter out of the box.
* **Centralized Configuration:** Easily customize installation paths, shortcuts, and UI tweaks via `config.txt`.
* **Clean & Transparent:** Pure PowerShell with no external dependencies or compiled binaries.

## 📋 Prerequisites
* **OS:** Windows 10 / Windows 11 (x64)
* **PowerShell:** Version 5.1 or later
* **Privileges:** Administrator rights required

## 📁 Repository Structure
```text
├── install-foxit.ps1   # Main deployment and configuration script
├── config.txt          # User-editable parameters and feature flags
├── README.md           # Project documentation
└── LICENSE             # MIT License
```

## 🚀 Quick Start

1. **Clone the repository** (or download the files as a ZIP):
   ```powershell
   git clone https://github.com
   cd foxit-pdf-reader-scripts
   ```

2. **Review `config.txt`** and adjust the flags (`1` = Enable, `0` = Disable) to match your preferences.

3. **Run PowerShell as Administrator** and execute the script:
   ```powershell
   .\install-foxit.ps1
   ```

> **Note:** If script execution is restricted on your machine, allow it for the current session before running:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope Process
> ```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to open an issue or submit a pull request if you have ideas for additional registry tweaks or deployment flags.

## 📄 License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
