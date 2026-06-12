# Research: sources/linux/drivers/thermal/Makefile

## Purpose

This Makefile maps thermal Kconfig symbols to compiled objects. It builds the thermal core composite object, optional netlink/debugfs/hwmon/OF helpers, governors, cooling devices, platform thermal drivers, and vendor subdirectories.

## Important APIs/data structures

- `thermal_sys-y` defines the core thermal framework object list.
- `thermal_sys-$(CONFIG_*)` conditionally adds framework features, governors, and cooling devices.
- `obj-$(CONFIG_THERMAL) += thermal_sys.o` builds the core framework.
- Platform mappings include `obj-$(CONFIG_AIROHA_THERMAL) += airoha_thermal.o` and `obj-$(CONFIG_AMLOGIC_THERMAL) += amlogic_thermal.o`.
- `obj-y += .../` entries always descend into vendor subdirectories, where their own Kconfig/Makefile logic controls object selection.

## Control flow

There is no runtime flow. Kbuild evaluates `CONFIG_*` symbols, composes `thermal_sys.o` from enabled core components, and builds selected platform objects or subdirectories.

## Dependencies

The file depends on symbols defined in `drivers/thermal/Kconfig` and vendor Kconfig files. It adds include-path flags for `thermal_core.o` and `gov_power_allocator.o`.

## Integration points

The object selections here are the build counterpart to the Kconfig menu. Platform drivers such as Airoha and Amlogic become available only when their symbols select the corresponding object here. The thermal core object is linked into the kernel or module based on `CONFIG_THERMAL`.

## Risks

Kconfig/Makefile drift can create selectable symbols that do not build objects or objects that cannot be selected. Always-descended vendor directories may increase compile surface even when no driver inside is selected. Adding new thermal core components requires updating `thermal_sys-y` or the relevant conditional list.

## Test/build signals

Build tests should inspect that enabling each symbol produces the expected object. Specifically, `CONFIG_AIROHA_THERMAL` should build `airoha_thermal.o`, `CONFIG_AMLOGIC_THERMAL` should build `amlogic_thermal.o`, and enabling/disabling framework features should add/remove the matching `thermal_sys` members.
