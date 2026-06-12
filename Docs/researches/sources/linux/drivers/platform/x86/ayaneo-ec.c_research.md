# Research: sources/linux/drivers/platform/x86/ayaneo-ec.c

## Purpose

`ayaneo-ec.c` is a DMI-gated platform driver for AYANEO handheld embedded-controller features. Depending on model quirks, it exposes fan monitoring/control through hwmon, charge inhibition through a power-supply extension, and detachable controller module state/control through sysfs.

## Important APIs and Data Structures

- `struct ayaneo_ec_quirk` declares per-model feature support: fan control, charge control, and magic modules.
- `struct ayaneo_ec_platform_data` stores the platform device, selected quirks, battery hook, hwmon mutex, and suspend/restore flags.
- `dmi_table` maps AYANEO board names to the appropriate quirk set, from fan-only devices through `AYANEO 3` magic-module support.
- EC registers encode PWM mode/value, fan RPM, charge behavior, controller power, and module connection bits.
- `ayaneo_ec_hwmon_ops` exposes fan input and PWM input/enable.
- `ayaneo_psy_ext` adds `POWER_SUPPLY_PROP_CHARGE_BEHAVIOUR` support to ACPI battery power supplies.
- The `controller_power` and `controller_modules` device attributes expose magic-module control and connection state.

## Control Flow

Module init creates a bundled platform device/driver. Probe finds the first matching AYANEO DMI entry, allocates platform data, initializes the hwmon mutex, stores quirk data, and conditionally registers subsystems. Fan-capable devices register `ayaneo_ec` hwmon with one fan channel and PWM controls. Charge-control devices register an ACPI battery hook that attaches the AYANEO power-supply extension to detected batteries. Magic-module sysfs attributes are registered as device groups on the platform driver and made visible only when the selected quirk enables them.

Hwmon reads fan speed by reading two EC bytes from `AYANEO_FAN_REG` and `AYANEO_FAN_REG + 1`; PWM input reads a 0-100 EC percentage and scales to 0-255; PWM enable maps EC auto/manual values to standard hwmon values 2 and 1. Hwmon writes map standard PWM mode values back to EC auto/manual values and scale PWM input from 0-255 to 0-100.

The power-supply extension reads and writes `POWER_SUPPLY_PROP_CHARGE_BEHAVIOUR`, mapping kernel `AUTO` and `INHIBIT_CHARGE` states to EC values `0xaa` and `0x55`.

Magic-module sysfs writes `controller_power` as a boolean mapped to EC `0xff` or `0xfe`, and reads `controller_modules` by inverting the EC unconnected-module mask and printing `both`, `left`, `right`, or `none`.

Hibernate freeze saves charge inhibition and manual PWM state. If manual fan control was active, it switches the EC back to auto fan mode before hibernation to reduce thermal risk. Restore reapplies charge inhibition when it had been active; PWM restoration is deferred until userspace writes PWM again.

## Dependencies

The driver depends on DMI matching, platform devices, ACPI EC byte access through `ec_read()`/`ec_write()`, hwmon, ACPI battery hooks, power-supply extensions, sysfs attribute groups, mutex guards, and PM freeze/restore callbacks.

## Integration Points

- DMI gates the driver to named AYANEO boards.
- Hwmon exposes fan speed and PWM control under an `ayaneo_ec` device.
- ACPI battery integration extends existing battery power supplies with charge-behavior control.
- Platform device groups expose magic-module sysfs only on devices with `.has_magic_modules`.
- PM integration protects fan behavior and restores charge-limit state around hibernation.

## Risks

- EC register semantics are model-dependent; incorrect DMI quirk assignment could expose unsupported controls.
- Fan control writes directly to EC registers. Manual fan state is intentionally released on hibernation, but restore relies on later userspace PWM writes rather than immediate PWM reapplication.
- Charge-control state cannot be independently validated beyond EC byte reads and writes.
- Magic-module status uses an inverted unconnected mask, which is easy to misread when extending module states.
- The source snapshot contains a duplicated `guard(mutex)(&data->hwmon_lock);` in `ayaneo_ec_write()`, which is a suspicious build/logic signal because nested acquisition of the same mutex in the same scope would be problematic if it compiles.

## Test and Build Signals

- Build coverage needs ACPI EC access, DMI, hwmon, power supply, ACPI battery hooks, PM sleep, and sysfs groups.
- Runtime validation should cover each quirk class: fan-only, fan plus charge-control, and `AYANEO 3` magic modules.
- Hardware tests should verify fan RPM scaling, PWM 0-255 to EC 0-100 scaling, auto/manual mode, charge behavior persistence, controller power toggling, module connection strings, freeze/restore, and behavior after failed hibernation.
- Logs and return codes from `ec_read()`, `ec_write()`, hwmon registration, battery hook registration, and sysfs access are the key diagnostic signals.
