# Research: sources/linux/drivers/hwmon/dell-smm-hwmon.c

## Purpose
This file implements the Dell laptop SMM/i8k hwmon driver. It exposes Dell BIOS-provided temperature sensors, fan tachometer readings, fan labels, fan target/nominal speeds, PWM-style fan control, optional thermal cooling devices, and the legacy `/proc/i8k` interface when enabled.

## Important APIs and Data Structures
- `struct smm_regs` is the register frame passed to Dell SMM or WMI SMM calls.
- `struct dell_smm_ops` abstracts the transport: legacy CPU0 SMM I/O or WMI method invocation.
- `struct dell_smm_data` stores the selected SMM ops, mutex, fan multiplier/max state/PWM multiplier, detected fan presence, cached fan types, nominal speed tables, and temperature sensor types.
- `struct dell_smm_cooling_data` binds a fan channel to a thermal cooling device.
- Module parameters include `force`, `ignore_dmi`, `restricted`, `power_status`, `fan_mult`, and `fan_max`; internal DMI tables tune or disable risky BIOS calls.
- Main hardware helpers include `dell_smm_call()`, `i8k_get_fan_status()`, `i8k_get_fan_speed()`, `i8k_get_fan_type()`, `i8k_set_fan()`, `i8k_get_temp()`, and `i8k_enable_fan_auto_mode()`.

## Control Flow
Module initialization first applies DMI configuration and blacklists. It tries the legacy SMM path by checking DMI and Dell SMM signatures; if unavailable it registers the WMI backend. Legacy probing creates a platform bundle and calls `dell_smm_probe()`, while WMI probing validates signatures through the WMI method. Both paths call `dell_smm_init_data()` and `dell_smm_init_hwmon()`.

`dell_smm_init_hwmon()` probes up to ten temperature channels, probes up to four fans, registers optional thermal cooling devices, and builds nominal speed tables for fan states. The hwmon callbacks then perform live SMM calls for reads and writes. The visibility callback hides absent sensors, disabled fan support, unavailable labels, and unsupported PWM controls. The legacy `/proc/i8k` path uses the same SMM helpers for ioctls and a formatted status line.

## Dependencies
The driver depends on x86/Dell firmware behavior, DMI matching, WMI/ACPI for modern systems, hwmon, thermal cooling device APIs, procfs/i8k UAPI when `CONFIG_I8K` is enabled, CPU hotplug read locking, `smp_call_on_cpu()` for legacy SMM, and capability checks for restricted fan control and serial exposure.

## Integration Points
Integration occurs through either a platform device named after `KBUILD_MODNAME` for legacy SMM or a WMI driver matching `F1DDEE52-063C-4784-A11E-8A06684B9B01`. The registered hwmon device is `dell_smm`. Thermal integration registers `dell-smm-fanN` cooling devices per detected fan. Optional `/proc/i8k` preserves compatibility with old userspace tools and ioctl constants.

## Risks
- Legacy SMM calls execute firmware code on CPU0 and can hang or take too long; the driver warns once if a call exceeds `DELL_SMM_MAX_DURATION`.
- DMI blacklist and whitelist coverage is critical because some Dell BIOSes have unsafe fan-support or fan-type calls.
- Fan writes can override BIOS cooling policy; the code uses `restricted` permissions and forces max fan when leaving automatic mode without `auto_fan`, but platform-specific firmware behavior remains risky.
- `i8k_get_temp()` filters known invalid values such as `0x99` and values over 127 C, but other firmware anomalies may still leak through.
- WMI response parsing requires a precise buffer layout for four register values; malformed ACPI responses fail probe or calls.

## Test and Build Signals
Build signals include successful compilation with hwmon, DMI, thermal, WMI, and optional `CONFIG_I8K` coverage. Runtime validation should check legacy and WMI probe paths separately, absence/presence visibility for temp/fan/pwm channels, `/proc/i8k` permissions under `restricted`, fan write clamping, thermal cooling device state mapping, and behavior on systems covered by blacklist tables.
