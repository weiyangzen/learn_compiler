# Research: sources/linux/drivers/platform/x86/oxpec.c

## Purpose
`oxpec.c` supports embedded-controller features on OneXPlayer, AOKZOE, and OrangePi handheld/portable systems. It exposes fan RPM and PWM control via hwmon, turbo-button takeover and turbo LED sysfs attributes, and battery charge-control extensions for selected boards.

## Important APIs/Data Structures
`enum oxp_board` identifies board families selected from a large DMI table. EC access is wrapped by `read_from_ec()` and `write_to_ec()` using the ACPI global lock and `ec_read`/`ec_write`. HWMON operations are defined by `oxp_ec_chip_info`. Battery integration uses `oxp_psy_ext` and an `acpi_battery_hook`.

## Control Flow
Module init finds a DMI match, stores the board enum, rejects old non-AMD OneXPlayer Mini matches, and creates a bundled platform device. Probe registers the `oxp_ec` hwmon device and, for supported boards, registers a battery hook. HWMON read/write dispatch selects board-specific fan/PWM registers and scaling ranges. Sysfs visibility callbacks expose turbo attributes only on boards with support.

## Dependencies
The driver depends on DMI, ACPI EC access, ACPI global lock support, hwmon, platform devices, x86 CPU vendor data, and ACPI battery/power-supply extension APIs.

## Integration Points
Userspace sees fan and PWM attributes under hwmon. `tt_toggle` and `tt_led` are platform-device sysfs attributes gated by board support. Power-supply extensions expose `CHARGE_BEHAVIOUR` and `CHARGE_CONTROL_END_THRESHOLD` for X1/G1/Fly-class boards.

## Risks
Board support is heavily DMI-string-dependent. EC register layouts and PWM scaling differ by board, so incorrect board classification can write wrong EC offsets. `read_from_ec()` returns immediately on `ec_read()` failure inside the lock-acquired loop, which can skip `unlock_global_acpi_lock()` and leave the global ACPI lock held. Multi-byte fan reads assemble bytes with shifting logic that should be scrutinized for endian correctness.

## Test/Build Signals
Build requires ACPI EC, hwmon, x86 CPU data, and power-supply battery hook support. Runtime evidence includes DMI board match, `oxp_ec` hwmon registration, correct fan RPM/PWM values, visible turbo attributes on supported boards, and battery charge controls on supported models.
