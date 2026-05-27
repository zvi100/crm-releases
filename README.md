# Rent Aid CRM Releases

This public repository contains release files only for the Rent Aid CRM desktop updater.

The private source repository publishes these assets here:

- `Crm.Desktop-<version>.exe`
- `Crm.Desktop-<version>.exe.sha256`

The desktop app checks the latest public GitHub Release from this repository, verifies the SHA-256 value, downloads the EXE into its portable `Updates` folder, and installs it after the app closes.

Do not put source code or secrets in this repository.