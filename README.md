<p align="center">
  <img src="assets/fresh-fan-manager.png" alt="Fresh Fan Manager logo" width="120" />
</p>

<h1 align="center">Fresh Fan Manager (<code>fresh-fan-manager</code>) — v2.0.0</h1>

<p align="center">
  <strong>Live Hardware Telemetry, Driver-Aware Fan Control &amp; Headless Thermal Watchdog for Linux.</strong>
</p>

<p align="center">
  <a href="https://github.com/tonythewizard/fresh-fan-manager/releases/latest"><img src="https://img.shields.io/github/v/release/tonythewizard/fresh-fan-manager?color=orange" alt="Latest Release" /></a>
  <a href="https://github.com/tonythewizard/fresh-fan-manager/actions/workflows/release.yml"><img src="https://img.shields.io/github/actions/workflow/status/tonythewizard/fresh-fan-manager/release.yml?label=Release%20workflow" alt="Release workflow status" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg" alt="GPL-3.0-or-later License" /></a>
  <img src="https://img.shields.io/badge/stack-Python%203.9%2B%20%2F%20Qt%206-3776AB.svg" alt="Python 3.9+ and Qt 6" />
  <img src="https://img.shields.io/badge/platform-Linux-2ea44f.svg" alt="Linux" />
  <img src="https://img.shields.io/badge/cooling-hwmon%20%2F%20Apple%20SMC-00599C.svg" alt="hwmon and Apple SMC cooling backends" />
  <img src="https://img.shields.io/badge/UI-6%20themes-informational.svg" alt="Six built-in themes" />
</p>

<p align="center">
  <img src="docs/screenshots/dark-essentials.png" alt="Fresh Fan Manager Essentials dashboard showing CPU, fan and power readings with quick controls" width="920" />
</p>

---

### Why Fresh Fan Manager?

**Fresh Fan Manager** combines a PySide6 dashboard and a Qt-free watchdog with cooling backends selected from the interfaces Linux exposes. Telemetry remains available on systems where firmware manages cooling.

#### 1. Driver-Aware Cooling & Fan Curves

- **Backend-specific presets.** Silent, Balanced and Performance map to ThinkPad fan levels, ASUS and Dell thermal profiles, hwmon duty cycles or Apple fan settings. Manual overrides use RPM targets, fan levels or PWM duty as supported by the controller.
- **Apple fan curves.** The visual editor writes mbpfan temperature thresholds, polling interval and fan speed limits, then requests a service restart. With the direct `applesmc` sysfs backend and an explicitly selected preset, the headless daemon adjusts fan 1 along a temperature-to-RPM curve. Compatible `/dev/smc` drivers provide a separate manual-control path.

#### 2. Thermal Safeguards & Privileged Controls

- **Return to automatic cooling.** The manual-control watchdog is enabled by default at **70°C**. It attempts to restore automatic control when the threshold is reached or CPU temperature is unavailable. Failed writes are surfaced, and the headless watchdog restores fans it owns on orderly shutdown.
- **Bounded stress testing.** The GUI offers **30, 60 and 90 second** runs using `stress-ng`, `stress` or a Python fallback. The workload stops if CPU temperature becomes unavailable or reaches the lower of the configured threshold and **90°C**. Cancellation terminates the workload's process group.
- **Authenticated writes.** Polkit authorizes system operations through the installed helper. The dashboard and daemon share a per-user controller lease. Application safeguards depend on a running process and supplement firmware and kernel thermal protection.

#### 3. Hardware Telemetry & Desktop Controls

- **Live system metrics.** Track CPU load, frequency and governor alongside package and core temperatures, a thermal heatmap, temperature history and throttling counters. The dashboard also shows fan RPM and limits, RAM, swap and zram, GPU activity, battery health and cycles, power, network rates, Wi-Fi details, disk SMART metrics and top processes by CPU or memory.
- **Quick controls and maintenance.** Adjust brightness, volume, mute and CPU turbo where supported. The helper handles memory-cache flushing, package-cache cleanup for pacman, APT and DNF, and journal cleanup. User cache, thumbnail and trash cleanup runs with desktop-user permissions.

#### 4. Configurable Dashboard, Tray & Mini Monitor

- **Twelve configurable cards.** Reorder, hide and adjust card density. Move the Essentials divider to choose what appears in the compact view. The window stays **360 logical pixels** wide and snaps vertically to card boundaries.
- **Six themes and eleven languages.** Choose Dark, Light, Sepia, High Contrast, Solarized Dark or Solarized Light, with transparency and optional background effects. English is the default and supplies fallback text for newer labels. Italian, Spanish, French, German, Portuguese, Russian, Chinese, Japanese, Arabic and Hindi are selectable.
- **Desktop modes.** Keep readings visible in a floating mini monitor, use the temperature-aware tray icon, or pin the dashboard using Qt's xcb platform.

---

### Screenshots

The gallery shows the actual Qt widgets rendered with reproducible demo telemetry. Select an image to open it at full resolution.

<table align="center">
  <tr>
    <td align="center" valign="top" width="50%">
      <a href="docs/screenshots/dark-all.png"><img src="docs/screenshots/dark-all.png" alt="All dashboard cards in Dark theme" width="260" /></a><br />
      <em>Dark theme · All Widgets</em>
    </td>
    <td align="center" valign="top" width="50%">
      <a href="docs/screenshots/light-all.png"><img src="docs/screenshots/light-all.png" alt="All dashboard cards in Light theme" width="260" /></a><br />
      <em>Light theme · All Widgets</em>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="docs/screenshots/dark-edit.png"><img src="docs/screenshots/dark-edit.png" alt="Layout editor with card order and visibility controls" width="230" /></a><br />
      <em>Layout editor · Order, visibility and density</em>
    </td>
    <td align="center" valign="top">
      <a href="docs/screenshots/dark-widget.png"><img src="docs/screenshots/dark-widget.png" alt="Pinned desktop widget in Dark theme" width="230" /></a><br />
      <em>Pinned desktop widget</em><br /><br />
      <a href="docs/screenshots/mini.png"><img src="docs/screenshots/mini.png" alt="Mini monitor showing CPU temperature and fan RPM" width="178" /></a><br />
      <em>Floating mini monitor</em>
    </td>
  </tr>
</table>

Additional themes · [Sepia](docs/screenshots/sepia-all.png) · [High Contrast](docs/screenshots/hicontrast-all.png) · [Solarized Dark](docs/screenshots/solarized_dark-all.png) · [Solarized Light](docs/screenshots/solarized_light-all.png)

---

### Architecture & Core Components

```text
fresh-fan-manager
  |-- Qt dashboard / tray / mini / widget --+
  `-- --daemon (headless watchdog) ----------+
                                            |
       +------------------------------------+
       |-- Shared settings and per-user controller lease
       |-- Telemetry -> sysfs / procfs / psutil / optional tools
       `-- Cooling backend -> pkexec / Polkit -> privileged helper
                                                   |-- procfs / sysfs
                                                   |-- /dev/smc / Intel SMC fallback
                                                   `-- mbpfan configuration / systemd
```

| Component | Responsibility |
| --- | --- |
| [Application entry point](fresh_fan_manager.py) · [Qt interface](ui/) | CLI dispatch, display-server selection, dashboard, layout editor, tray and mini monitor |
| [Telemetry](core/sensors.py) · [Apple SMC access](core/macsmc.py) | Hardware snapshots from kernel interfaces, psutil and optional utilities, including fan reads through compatible SMC drivers |
| [Cooling backends](core/mbpfan_ctrl.py) · [Fan-curve editor](ui/curve_editor.py) | Interface detection, presets, manual overrides and mbpfan configuration |
| [Headless daemon](core/daemon.py) · [Controller lease](core/runtime.py) · [Settings](core/config.py) | Background thermal monitoring, controller ownership and persistent preferences |
| [Privileged helper](bin/macfan-helper) · [Polkit policy](policies/org.freshfan.manager.policy) · [Native SMC library](native/smc_port_lib.c) | Authenticated operations and an optional port-I/O fallback on detected Intel Apple hardware using a trusted, root-owned library |
| [User service](autostart/fresh-fan-daemon.service) · [Release workflow](.github/workflows/release.yml) | systemd startup and restart on failure, plus automated tests, packaging and release checksums |

#### Cooling Compatibility

| Backend | Required Linux interface | Available controls |
| --- | --- | --- |
| Lenovo ThinkPad | `/proc/acpi/ibm/fan` with fan control enabled in the driver | Preset levels, manual levels and automatic mode |
| ASUS, including compatible ROG/TUF models | `asus-nb-wmi/throttle_thermal_policy` or `fan_boost_mode` | Platform thermal profiles |
| Dell | `dell-laptop/thermal_profile` | Quiet, balanced and performance profiles |
| Intel Apple Mac | `applesmc` sysfs fan controls | Fan readings, manual RPM and automatic mode |
| Apple SMC device | Compatible `/dev/smc` ioctl interface | Fan readings and supported manual RPM and automatic commands, with optional x86 port fallback on Intel Apple hardware |
| Generic hwmon PWM | `pwm[1-9]` and its matching enable interface | Fixed-duty presets, manual PWM and automatic mode where supported |
| mbpfan | Installed mbpfan service and compatible SMC driver | Presets, editable temperature and RPM thresholds, and service restart |
| Firmware-managed cooling | Readable sensors | Telemetry with cooling left under firmware control |

Generic PWM can work on Framework, HP, Acer, Tuxedo, Clevo and desktop boards when the driver exposes a compatible interface. Confirm that the **first detected PWM channel** controls the intended fan. Driver interfaces and permissions determine availability. Apple T2 and Apple Silicon fan control remain physically unvalidated.

#### Telemetry & Platform Compatibility

| Area | Data source or runtime requirement |
| --- | --- |
| CPU and SoC | Intel `coretemp`, AMD `k10temp` and `zenpower`, and readable hwmon temperatures from sources such as `cpu_thermal`, `soc_thermal` and `acpitz` |
| GPU | Intel DRM frequency and engine counters (i915-style interfaces), AMDGPU utilization and hwmon frequency, or `nvidia-smi` |
| Power and memory | Linux power-supply interfaces and platform readings, plus psutil and Linux memory statistics for RAM, swap and zram |
| Storage and networking | Root-device detection including Btrfs subvolume sources, sysfs and optional SMART tools, Apple SMC disk-temperature fallback, interface counters and available Wi-Fi tools |
| X11 and XWayland | Qt xcb window and pinned widget. XWayland positioning depends on the compositor, and tray mode requires a tray host |
| Native Wayland | Regular Qt window and mini monitor with the Qt Wayland plugin installed. The compositor controls absolute positioning |
| Headless Linux | `--daemon` runs without Qt or a display. Hardware writes still require authorization |

The release workflow targets **amd64/x86_64** native packages. Debian and Arch also provide **arm64/aarch64** build paths. ARM builds remain unvalidated and omit the native Intel SMC library. Local read-only validation exercised macsmc, CPU temperature, one fan, RAM, GPU and network telemetry. Battery and disk readings were unavailable in that session. [Validation report](docs/VALIDATION.md)

---

### Quick Start & Installation

#### Prebuilt Packages

Download the package matching your distribution and architecture, plus `SHA256SUMS`, from [GitHub Releases](https://github.com/tonythewizard/fresh-fan-manager/releases/latest). Run the relevant command from the download directory.

```bash
# Debian / Ubuntu family
sudo apt install ./fresh-fan-manager_2.0.0_amd64.deb

# Arch Linux family
sudo pacman -U ./fresh-fan-manager-2.0.0-1-x86_64.pkg.tar.zst

# Fedora 44
sudo dnf install ./fresh-fan-manager-2.0.0-1.fc44.x86_64.rpm
```

RPMs are built on Fedora 44. On compatible systems, use the package manager to resolve dependencies and substitute the exact filename. openSUSE users can use the Zypper route in the source installer. Releases also provide a Python wheel and source distribution. [v2.0.0 release notes](docs/releases/v2.0.0.md)

#### Install from Source with System Integration

Requires **Python 3.9+**, **psutil 5.9+** and **PySide6 6.5–6.x** for the GUI. A desktop Polkit agent handles authentication, and GCC builds the optional native SMC library on x86. Optional integrations use `smartctl` for SMART, `wpctl` or `pactl` for audio, and mbpfan for compatible Apple setups.

```bash
git clone https://github.com/tonythewizard/fresh-fan-manager.git
cd fresh-fan-manager
./install.sh
fresh-fan-manager
```

The installer selects pacman, APT, DNF or Zypper when available. It prepares the Python environment and installs the launcher, desktop menu entry, per-user widget autostart, privileged helper, Polkit policy, SMC udev rule and user service where the systemd user unit directory exists. The native packages also provide system integration, including the user service on systemd-capable installations. If the installer detects Apple SMC fan controls at a supported platform sysfs path, it attempts to enable and start mbpfan. The shipped udev rule makes `/dev/smc` readable while writes require elevated privileges.

#### Run from a Checkout or Install with pipx

```bash
python3 -m venv --system-site-packages .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python fresh_fan_manager.py
```

```bash
pipx install 'fresh-fan-manager[gui] @ git+https://github.com/tonythewizard/fresh-fan-manager.git'
```

These routes provide the Python application. Use the full installer or a native package to deploy the privileged helper, Polkit policy, udev rule, optional SMC library and systemd service. A checkout can use a previously installed helper, so deploy matching components when testing privileged changes.

#### CLI & Headless Service

```bash
fresh-fan-manager             # Open the dashboard
fresh-fan-manager --mini      # Start the floating mini monitor
fresh-fan-manager --settings  # Open Preferences at startup
fresh-fan-manager --tray      # Start hidden in the system tray
fresh-fan-manager --widget    # Start pinned desktop mode using xcb
fresh-fan-manager --daemon    # Start the Qt-free watchdog
fresh-fan-manager --version   # Print the application version
fresh-fan-manager --help      # Show options (-h also works)
```

With the user service installed, close the GUI before starting the daemon.

```bash
systemctl --user enable --now fresh-fan-daemon.service
systemctl --user status fresh-fan-daemon.service
journalctl --user -u fresh-fan-daemon.service

# Release the controller lease before opening the GUI
systemctl --user stop fresh-fan-daemon.service
```

A headless session without a Polkit agent may fail to authorize writes. Check the user journal for errors, and coordinate separate user sessions and external fan daemons so they avoid competing for the same controller.

#### Updates, Diagnostics & Removal

- **Release updates.** Preferences offers manual, daily and weekly checks against the public GitHub Releases API without hardware telemetry. Automatic checks are off by default. A title-bar indicator opens release notes and download links. For Git checkouts, the update action opens the [checkout updater](tools/update_checkout.sh), which requires a clean `main` branch and the expected origin, fast-forwards and runs `make update`. Restart afterward.
- **Diagnostics.** Check the detected backend and kernel interface when fan controls are missing. For failed writes, check the installed helper and Polkit agent. For incomplete SMART readings, check smartmontools, device visibility and access permissions. Include the app version, distribution, kernel, display server, hardware model, backend and reproduction steps when reporting a problem. Logs are available from the GUI's **Log** button or at `~/.local/share/fresh-fan-manager/fresh-fan-manager.log`. [GitHub Issues](https://github.com/tonythewizard/fresh-fan-manager/issues)
- **Removal.** Run `./uninstall.sh` from the checkout for a script installation. It removes system integration and lets you retain or remove user settings and logs. Remove native packages through the package manager. [Uninstaller](uninstall.sh)

#### Build & Validate

```bash
make test          # Regression suite and Python, Qt, shell and native C checks
make layouts       # Check all 4,096 card visibility combinations
make screenshots   # Regenerate gallery images from demo telemetry
make deb           # Build a Debian package
make arch          # Build an Arch package with makepkg
make rpm           # Build an RPM with rpmbuild
make all-pkgs      # Build all native package formats
```

Native artifacts go to `dist/`. With the Python `build` module installed, run `python -m build` for a wheel and source distribution. The test target uses `.venv` when available and accepts `PYTHON=...` to select an interpreter. [Makefile](Makefile) · [Validation report](docs/VALIDATION.md) · [Roadmap](roadmap.md)

---

### License

Fresh Fan Manager is licensed under the **GNU General Public License, version 3 or later** (`GPL-3.0-or-later`). [LICENSE](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md)
