# Research: sources/linux/include/linux/iscsi_boot_sysfs.h

## Purpose
This header declares the sysfs object model for exporting iSCSI boot information to user space.

## Important APIs and Data Structures
Enums describe Ethernet, target, initiator, and ACPI table properties. `struct iscsi_boot_kobj` wraps a kobject, attribute group, list node, driver data, show/visibility/release callbacks. `struct iscsi_boot_kset` tracks a kset and object list. APIs create initiator, ethernet, target, and ACPI table objects, create global or host ksets, and destroy a boot kset.

## Control Flow
A low-level driver creates a boot kset, then creates child kobjects for each boot-data category with callbacks that expose property values. Destroying the kset releases objects and driver-specific data through release callbacks.

## Dependencies
The header depends on kobject/kset/list/attribute-group types being available to includers and uses sysfs permission type `umode_t`.

## Integration Points
It integrates iSCSI boot firmware or driver data with sysfs, allowing user space to inspect boot NIC, target, initiator, and ACPI table information.

## Risks
Callbacks own visibility and formatting; wrong property indexes or missing release functions can expose bad sysfs data or leak driver data. Sensitive CHAP secrets appear as defined properties and need proper visibility handling.

## Test/Build Signals
Tests should cover kset creation/destruction, each kobject category, show and visibility callbacks, release callback execution, and sysfs attributes for all enum properties.
