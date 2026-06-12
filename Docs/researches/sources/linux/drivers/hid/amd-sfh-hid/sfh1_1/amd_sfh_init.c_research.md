# Research: sources/linux/drivers/hid/amd-sfh-hid/sfh1_1/amd_sfh_init.c

## Purpose
This file initializes AMD SFH 1.1 devices, discovers sensors from the firmware shared-memory base area, creates HID devices, manages PM, toggles HPD, and wires SFH 1.1-specific MP2 operations into the common driver.

## Important APIs/Data Structures
- `amd_sfh1_1_init()` maps the virtual sensor memory region and starts SFH 1.1 HID initialization.
- `amd_sfh1_1_hid_client_init()` discovers sensors, allocates reports, starts sensors, and probes HID devices.
- `amd_sfh_hid_client_deinit()` stops sensors and removes virtual HID devices.
- `amd_sfh_resume()` and `amd_sfh_suspend()` implement SFH 1.1 PM behavior.
- `amd_sfh_toggle_hpd()` controls HPD enablement from sysfs.
- `amd_sfh_set_ops()` installs SFH 1.1 command, interrupt, PM, and remove ops.

## Control Flow
`amd_sfh1_1_init()` reads the physical base from a C2P register, maps 128 KiB, waits for firmware, validates firmware version and sensor list, sets ops, initializes interrupts, then initializes HID clients. Client init handles SRA specially, starts other sensors after a stop/reset sequence, probes HID devices, and records HPD/ALS/SRA presence.

## Dependencies
It depends on the SFH 1.1 interface layer, shared HID client functions, descriptor callbacks, MMIO mapping, and common AMD SFH state.

## Integration Points
`amd_sfh_pcie.c` schedules this path when the PCI ID carries `sfh1_1_ops`. The exported HPD toggle is called from the PCI sysfs attribute.

## Risks
The fixed firmware wait and memory-region derivation are hardware-sensitive. HPD is intentionally left alone during suspend/resume because sysfs owns policy, so state transitions must stay consistent.

## Test/Build Signals
Runtime signals include mapped `vsbase`, nonzero firmware version/sensor list, successful SRA/HPD/ALS presence tracking, HID device creation, HPD sysfs toggling, and clean PM/remove paths.
