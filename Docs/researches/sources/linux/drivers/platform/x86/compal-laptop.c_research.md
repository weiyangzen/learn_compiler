# Research: sources/linux/drivers/platform/x86/compal-laptop.c

## Purpose
`compal-laptop.c` is a platform driver for selected Compal-built laptops and Dell Mini/Inspiron models using embedded-controller registers for backlight, wireless rfkill, wake controls, fan monitoring/control, temperature sensors, and battery data. Basic backlight and rfkill support is available on recognized systems; the broader hwmon, power-supply, and wake sysfs interfaces are enabled only for DMI matches that set `extra_features`.

## Important APIs/Data Structures
The central private state is `struct compal_data`, which stores fan-control state and cached battery identity strings used by the `power_supply` callbacks. Hardware access is through ACPI EC helpers such as `ec_read`, `ec_write`, and `ec_transaction`. User-facing integration uses `backlight_device_register`, `rfkill_alloc`/`rfkill_register`, `devm_hwmon_device_register_with_groups`, `power_supply_register`, and platform-device sysfs groups. The `pwm_lookup_table` maps linear `pwm1` inputs onto non-linear EC values.

## Control Flow
`compal_init()` rejects systems without ACPI, then requires a DMI match unless `force=1` is supplied. It optionally registers a vendor backlight device, registers the platform driver, creates the platform device, and sets up WLAN/Bluetooth rfkill devices. `compal_probe()` does almost nothing unless `extra_features` is true; in that case it allocates `compal_data`, initializes fan state, creates wake sysfs attributes, registers hwmon, reads battery identity fields, and registers a battery power supply. Removal resets fan control to motherboard mode and unregisters extra interfaces.

## Dependencies
The driver depends on ACPI EC access, DMI matching, ACPI video backlight policy, backlight, rfkill, hwmon, sysfs, and power-supply subsystems. It has no local dependency on the Dell SMBIOS modules despite covering some Dell systems.

## Integration Points
Userspace sees `/sys/class/backlight/compal-laptop`, `/sys/class/rfkill/*`, `/sys/class/hwmon/*`, `/sys/class/power_supply/compal-laptop`, and platform attributes under `/sys/devices/platform/compal-laptop/`. The DMI table controls safe autoloading and whether advanced features are enabled.

## Risks
The driver performs direct EC register reads/writes with model-specific addresses, so incorrect DMI coverage or forced loading can affect fan, radio, battery, or backlight behavior. Fan PWM control is explicitly empirical. Several paths use global rfkill/backlight pointers and manual unwind, so partial initialization failures need careful cleanup review. The local source also shows syntax-looking anomalies around `bat_is_present()` with an extra `{`, which is a build risk in this snapshot.

## Test/Build Signals
Build coverage needs `CONFIG_ACPI`, backlight, rfkill, hwmon, and power-supply enabled. Runtime validation requires matched hardware or `force=1`; useful signals are successful module load, backlight brightness round-trip, rfkill state changes, hwmon readings, and no EC errors. A compile check should catch the apparent brace issue before any runtime testing.
