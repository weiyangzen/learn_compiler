# Research: sources/linux/include/linux/intel_tpmi.h

## Purpose
Declares Intel TPMI feature identifiers and helper APIs for TPMI auxiliary devices.

## Important APIs/Data Structures
Version macros extract major/minor fields. `enum intel_tpmi_id` names feature IDs. APIs register/unregister TPMI notifiers, fetch platform data/resources/resource counts, query feature access status, and get debugfs directories.

Structures: `struct oobmsm_plat_info`, `struct resource`, `struct dentry`.
Enums: `enum intel_tpmi_id`.
Representative macros/constants: `_INTEL_TPMI_H_`, `TPMI_VERSION_INVALID`, `TPMI_MINOR_VERSION`, `TPMI_MAJOR_VERSION`, `TPMI_CORE_INIT`, `TPMI_CORE_EXIT`.
Representative prototypes/inlines: `int tpmi_register_notifier(struct notifier_block *nb);`; `int tpmi_unregister_notifier(struct notifier_block *nb);`; `int tpmi_get_resource_count(struct auxiliary_device *auxdev);`.

## Control Flow
TPMI core discovers auxiliary feature devices; feature drivers query resources and status, subscribe to init/exit notifications, and expose debugfs state.

## Dependencies
- Direct includes: `linux/bitfield.h`.

## Integration Points
Ties auxiliary bus devices to Intel VSEC/TPMI discovery and PMT-style platform data.

## Risks
Feature access can be read-blocked or write-blocked. Drivers must check resource counts and feature status before mapping or touching registers.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
