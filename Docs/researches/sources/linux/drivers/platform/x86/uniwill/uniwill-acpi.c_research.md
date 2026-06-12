# Research: sources/linux/drivers/platform/x86/uniwill/uniwill-acpi.c

## Purpose
Implements the main Uniwill notebook extras driver. It exposes EC-backed sysfs controls, hwmon sensors, multicolor lightbar LEDs, battery health/charge-limit extension properties, hotkey input events, and suspend/resume restoration for supported Uniwill-derived laptops.

## Important APIs/Data Structures
`struct uniwill_data` holds the ACPI handle, regmap, feature bitmap, battery hook state, LED state, input device, notifier block, and locks. `struct uniwill_device_descriptor` supplies per-DMI feature masks and optional probe callbacks. The file defines many EC register constants, `uniwill_ec_bus`, `uniwill_ec_config`, sparse keymap entries, sysfs attributes, `hwmon_ops`, a multicolor LED class device, a `power_supply_ext`, ACPI platform driver data, and a large DMI table.

## Control Flow
`uniwill_init()` matches DMI or honors `force`, copies the device descriptor, registers the ACPI platform driver, then manually registers the WMI event driver. Probe initializes regmap over ACPI `ECRR`/`ECRW`, enables manual EC control, applies descriptor-specific probing, then initializes battery, LED, hwmon, NVIDIA CTGP, USB-C power priority, and input/WMI notifier support. Runtime WMI notifications update batteries, restore USB-C priority, notify sysfs, or report sparse keymap events. Suspend caches volatile state and disables CTGP; resume syncs regmap and restores feature state.

## Dependencies
Depends on ACPI method evaluation, regmap, DMI, HWMON, input sparse keymap, ACPI battery hooks, power supply extensions, multicolor LED class, mutex/cleanup helpers, and the notifier API from `uniwill-wmi.c`.

## Integration Points
Integrates with ACPI device `INOU0000`, WMI events from `uniwill-wmi.c`, sysfs device attributes, hwmon, LED subsystem, power supply core, and input subsystem. DMI driver data maps model names to feature availability.

## Risks
EC register semantics are hardware-specific and sometimes volatile; incorrect feature masks can expose unsupported controls. The `force` parameter assumes all features and can be unsafe. Manual control must be cleared on shutdown/removal paths. Suspend/resume restoration relies on cached state and can diverge if firmware changes values asynchronously. Battery software extension lifetime and lightbar AC/battery mirrored writes are subtle integration points.

## Test/Build Signals
Build with all Kconfig dependencies enabled. Runtime signals include successful DMI match, `INOU0000` platform probe, regmap reads of project/system IDs, created sysfs attributes matching feature masks, hwmon sensor visibility, LED registration, power supply extension properties, and input events from WMI notifications.
