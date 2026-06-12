# Research: sources/linux/include/acpi/battery.h

## Purpose
Defines the Linux ACPI battery class constants, battery notification codes, and hook registration interface used by companion drivers that augment ACPI battery power supplies.

## Important APIs/Data Structures
Important items are `ACPI_BATTERY_CLASS`, notification constants for status, info, and threshold changes, `struct acpi_battery_hook`, and the registration functions `battery_hook_register()`, `battery_hook_unregister()`, and `devm_battery_hook_register()`.

## Control Flow
Battery extensions register hooks. The ACPI battery driver later calls the hook callbacks when a `struct power_supply` battery is added or removed, and device-managed registration ties cleanup to a device lifetime.

## Dependencies
Includes Linux device and power-supply headers and uses `struct list_head` through the hook list member.

## Integration Points
Connects the ACPI battery driver with vendor/platform drivers that add battery-specific behavior, metadata, or policy around the generic power-supply object.

## Risks
Callbacks must tolerate hotplug and removal ordering. Hook implementations must not retain stale `power_supply` pointers after removal.

## Test/Build Signals
Build coverage comes from ACPI battery and platform drivers including this header. Runtime signals include hook callback execution on battery probe/remove and correct handling of ACPI battery notifications.
