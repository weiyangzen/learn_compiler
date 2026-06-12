# Research: sources/linux/drivers/platform/x86/dell/alienware-wmi-wmax.c

## Purpose
`alienware-wmi-wmax.c` implements the WMAX Alienware WMI backend. It covers AlienFX LED updates plus WMAX HDMI/amplifier/deep-sleep sysfs controls and newer AWCC thermal functionality through hwmon, platform_profile, and debugfs.

## Important APIs/Data Structures
The file defines WMAX method IDs, AWCC method IDs, thermal/fan/profile enumerations, and packed WMI argument structures. `struct awcc_quirks` enables hwmon, platform profile, and G-Mode behavior by DMI or module parameters. `struct awcc_priv` stores WMI device state, decoded system-description counts, supported platform-profile IDs, hwmon sensor maps, fan metadata, and GPIO count. `struct awcc_fan_data` stores fan IDs, RPM limits, auto-channel temperature mapping, and suspend boost cache.

## Control Flow
`alienware_wmax_wmi_init()` chooses AWCC quirks from DMI and applies unsafe force parameters before registering the WMI driver. On probe, AWCC-capable systems run `alienware_awcc_setup()`; otherwise the file registers AlienFX platform data with the base layer. AWCC setup reads the system description, validates resource counts, initializes hwmon and platform_profile if enabled, then creates debugfs. WMI helper wrappers issue thermal, fan, GPIO, and Game Shift commands. Suspend caches and clears fan boost; resume restores cached boost.

## Dependencies
The backend depends on WMI, DMI, hwmon, platform_profile, debugfs, bitmap helpers, PM hooks, and the common Alienware base. WMAX sysfs feature groups are exported to the base module through `alienware-wmi.h`.

## Integration Points
Userspace integration includes AlienFX LED and RGB zone controls, WMAX sysfs groups for HDMI/amplifier/deep-sleep, `alienware_wmi` hwmon sensors, `alienware-wmi` platform profiles, and per-device debugfs directories. G-Mode maps performance profile selection to AWCC Game Shift toggling on selected models.

## Risks
The driver trusts firmware-reported resource IDs after bounded count checks; malformed descriptions can still lead to missing or unmapped profiles. `force_*` module parameters can enable probing outside known-good hardware. Fan boost writes allow clamped raw 0-255 values, so thermal behavior depends on firmware safety. The local source contains typo-level comments and should be compiled because the file is large and macro-heavy.

## Test/Build Signals
Build with `CONFIG_ALIENWARE_WMI_WMAX=y` and `ACPI_PLATFORM_PROFILE`/HWMON. Runtime tests should verify WMI probe, visible sysfs groups gated by quirks, hwmon channel counts, profile get/set including G-Mode, suspend/resume fan-boost restoration, and debugfs GPIO file creation.
