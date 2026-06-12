# Research: sources/linux/drivers/power/supply/cros_charge-control.c

## Purpose
Adds ChromeOS EC charge-control support to an existing ACPI battery power supply. It does not create a new battery; instead it registers a power-supply extension exposing charge behaviour and, on newer EC command versions, charge-control thresholds.

## Important APIs/Data Structures
`struct cros_chctl_priv` stores the EC device, ACPI battery hook, selected EC command version, chosen `power_supply_ext`, mutex-protected cached behaviour, and start/end thresholds. The extension variants `cros_chctl_psy_ext_v1`, `_v2`, and `_v3` expose increasing property sets. Supported behaviours are auto, inhibit charge, and force discharge.

## Control Flow
`cros_chctl_probe()` rejects Framework systems with a custom charge-limit EC command unless the module parameter allows probing, discovers supported `EC_CMD_CHARGE_CONTROL` versions, chooses the newest extension shape, initializes cached defaults, sends an EC command to establish known state, and registers an ACPI battery hook. When a battery appears, `cros_chctl_add_battery()` attaches the extension. Property writes update cached values under `priv->lock` and call `cros_chctl_configure_ec()`, which maps Linux charge behaviour to EC modes and writes sustain-SOC bounds.

## Dependencies
Depends on ChromeOS EC command helpers, ACPI battery hooks, the power-supply extension API, DMI matching, mutex/guard helpers, and EC command definitions from `cros_ec_commands.h`.

## Integration Points
Integrates with the ACPI battery subsystem via `devm_battery_hook_register()`. Communicates with the EC using `EC_CMD_CHARGE_CONTROL` and command-version probing. Platform id is `"cros-charge-control"`.

## Risks
The driver intentionally caches state because EC API return semantics differ from sysfs expectations, so external EC changes bypassing the driver are not reflected. Threshold writes require ordering constraints and version-specific behavior, especially v2 where start threshold is synthesized. Incorrect Framework probing could conflict with vendor charge-limit support.

## Test/Build Signals
Build registration is through `module_platform_driver()` and `MODULE_DEVICE_TABLE(platform, ...)`. Runtime validation should check extension properties on the hooked battery, EC command version selection, threshold rejection for invalid ranges, and successful behavior synchronization after writes.
