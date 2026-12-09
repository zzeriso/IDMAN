# IDMAN Utility

A single-file Windows batch utility for managing Internet Download Manager (IDM). It provides installation detection, direct installation, launch and process management, system diagnostics, and registry-based activation and trial management — all through an organized menu.

Maintained by **ZERISO** — [ZERISO](https://github.com/zzeriso)  
Project Repository — [IDMAN](https://github.com/zzeriso/IDMAN)

---

## Changelog

**Version 5.0**

- **New Features**
  - Added direct IDM installation through winget.
  - Added an integrated changelog screen accessible from the main menu.
  - Added system and IDM diagnostics with automatic report generation.

- **Updates & Improvements**
  - Redesigned the main menu with structured, step-based navigation.
  - Reorganized menu options into functional sections.
  - Updated Help navigation to open the official IDMAN project repository.
  - Improved system and IDM diagnostics.
  - Refined console colors, separators, formatting and overall UI presentation.
  - Improved code organization and readability.

- **Fixes**
  - Fixed duplicate CMD and PowerShell windows.
  - Fixed color formatting on the simulated serial/registration screen.
  - Improved menu navigation and option handling.

- **Testing**
  - Tested menu options and their respective functionality.
  - Verified direct IDM installation and fallback handling.
  - Verified system and IDM diagnostics.

---

## Features

- **Automatic IDM Detection:** Detects IDM through its registered executable path, with standard installation directories as fallbacks.
- **Live Status Header:** Displays installation status, executable location, version, stored registration information and trial-freeze timestamp.
- **Direct Installation:** Installs IDM through winget using its package ID, with an official download-page fallback.
- **Installation Detection Refresh:** Re-scans the registry and standard installation paths to update IDM detection.
- **Process Management:** Launches and force-closes IDM without manually locating its executable.
- **System & IDM Diagnostics:** Checks Windows information, architecture, administrator privileges, PowerShell, winget availability, IDM installation and running processes. Generates a diagnostic report.
- **Activation Management:** Provides registry-based activation and registration management.
- **Trial Freeze:** Provides registry-based trial-state management.
- **Reset & Backup:** Exports relevant CLSID registry keys before resetting activation and trial-related data.
- **Update Persistence:** Designed to preserve trial-freeze and activation changes across IDM updates.
- **Integrated Changelog:** Displays version updates, new features, improvements and fixes directly inside the utility.
- **Single-File Design:** Includes embedded PowerShell functionality without requiring external script files.

---

## Installation & Usage

1. Install [Internet Download Manager](https://www.internetdownloadmanager.com/) or use option **1** to install it directly.
2. Download `IDMAN.cmd` from the [IDMAN repository](https://github.com/zzeriso/IDMAN).
3. Place it in a permanent folder, not inside an archive or `%TEMP%`.
4. Run the script and confirm the UAC prompt.
5. Select the required option from the main menu.

**Note:** The script automatically handles architecture detection, administrator privileges and console initialization. A normal double-click is sufficient once the UAC prompt is confirmed.

---

## Available Options

**1 — Direct Install IDM** `[Stable]`

Installs IDM using its winget package ID:

`Tonec.InternetDownloadManager`

- Automatically resolves the winget executable.
- Uses winget to install IDM.
- Opens the official IDM download page if winget is unavailable.
- Refreshes installation detection after installation.

**2 — Refresh Installation Detection**

Re-scans the registry and standard installation paths to update IDM detection.

**3 — Activate IDM / Registration** `[Beta]`

Attempts registry-based activation by generating registration details, writing registry values and applying CLSID key restrictions.

- Currently in early testing.
- Not guaranteed to work on every IDM installation.
- IDM may still display a registration warning.

**4 — Freeze 30-Day Trial Period** `[Recommended]`

Applies registry restrictions to manage the IDM trial countdown.

- Requires an internet connection during setup.
- Designed to persist across IDM updates.
- Recommended over the activation option while activation remains unreliable.

**5 — Reset Activation / Trial**

Backs up relevant CLSID registry keys, removes stored activation and trial values, and restores the `AdvIntDriverEnabled2` registry value.

- May resolve activation-related issues.
- Backups are saved with timestamps in `%SystemRoot%\Temp`.

**6 — Launch IDM**

Launches IDM directly from its detected installation directory.

- Checks whether IDM is installed.
- Reports errors if the executable cannot be located or launched.

**7 — Close IDM**

Force-closes `IDMan.exe` and reports its process status.

**8 — Run System & IDM Diagnostics** `[Stable]`

Runs system and IDM checks and generates a timestamped diagnostic report in `%TEMP%`.

Checks include:

- Windows name and version.
- System architecture.
- Administrator privileges.
- PowerShell availability.
- winget availability.
- IDM executable location.
- IDM version.
- IDM process status.

**9 — Help — Go to Repository**

Opens the official IDMAN project repository:

https://github.com/zzeriso/IDMAN

**0 — Exit**

Closes the utility.

**C — Changelog**

Displays the current version's new features, updates, fixes and improvements directly inside the utility.

---

## Command-Line Options

The following switches allow unattended execution:

| Switch | Function |
|---|---|
| `/act` | Activation mode |
| `/frz` | Trial freeze mode |
| `/res` | Reset mode |

**Internal switches:**

| Switch | Function |
|---|---|
| `-el` | Marks the process as already elevated. |
| `-qedit` | Disables QuickEdit and relaunches through `conhost.exe`. |

Unattended operations automatically close after a two-second delay.

---

## System Requirements

- Windows 7, 8, 8.1, 10 and 11.
- Compatible Windows Server versions.
- PowerShell with FullLanguage mode.
- Administrator privileges.
- winget (App Installer) for direct installation. Optional; the official IDM download page is used as a fallback.
- Supports x86, x64 and ARM64 environments.

---

## Technical Overview

IDM stores its registration, trial and related configuration information in per-user `DownloadManager` registry values and CLSID entries under the appropriate `HKCU` and `HKU` registry branches.

IDMAN identifies the active user SID and checks the corresponding registry hives before performing registry operations. PowerShell is embedded into the batch script to enumerate IDM-related CLSID entries and process their registry structures and stored values.

The utility also handles registry ownership and permissions when performing its activation, trial-freeze and reset operations.

Before destructive operations, relevant CLSID registry entries are exported to `%SystemRoot%\Temp\` for backup and possible manual restoration.

For winget installation, the script resolves the executable through its full path because its startup process modifies `PATH`. The WindowsApps directory is preserved to maintain access to the winget application alias.

PowerShell code is embedded directly inside the batch file and extracted using marker lines, keeping the utility portable and self-contained.

---

## Notes & Limitations

- IDMAN is an unofficial third-party utility.
- Registry modifications and permission changes are performed on Windows registry branches.
- Administrator privileges are required.
- Registry-based activation is still in beta and may not work reliably.
- Trial Freeze is the recommended option while activation remains unreliable.
- If IDM displays a registration warning after freezing, reinstall IDM and repeat the freeze process.
- winget is optional; the official download page is used as a fallback.
- Do not run the script from inside a ZIP archive or `%TEMP%`.
- Keep the script CRLF-terminated with one empty line at the end. IDMAN only warns about incorrect line endings; it does not automatically repair them.

**Manual line-ending repair (PowerShell):**

```powershell
$p = 'C:\path\to\IDMAN.cmd'
$t = [IO.File]::ReadAllText($p) -replace "`r`n","`n" -replace "`r","`n"
$t = $t.TrimEnd("`n") + "`n`n"
[IO.File]::WriteAllText($p, ($t -replace "`n","`r`n"), [Text.Encoding]::ASCII)
```

---

**Project:** [github.com/zzeriso/IDMAN](https://github.com/zzeriso/IDMAN)

**Maintainer:** [ZERISO](https://github.com/zzeriso)
