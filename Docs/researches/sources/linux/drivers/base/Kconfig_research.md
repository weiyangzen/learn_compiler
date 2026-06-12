# Research: sources/linux/drivers/base/Kconfig

## Purpose
Defines the build-time configuration surface for the Linux driver core under “Generic Driver Options,” including core device-model features, debug switches, devtmpfs behavior, auxiliary bus enablement, generic topology/NUMA support, and related test hooks.

## Important APIs/data structures
- Kconfig symbols rather than C APIs are the main interface here.
- Notable toggles in this file include `AUXILIARY_BUS`, `DEVTMPFS`, `DEBUG_DRIVER`, `DEBUG_DEVRES`, `GENERIC_ARCH_TOPOLOGY`, `GENERIC_ARCH_NUMA`, `SOC_BUS`, `DMA_SHARED_BUFFER`, and `FW_DEVLINK_SYNC_STATE_TIMEOUT`.
- It also sources subordinate Kconfig trees such as `drivers/base/firmware_loader/Kconfig`, `drivers/base/test/Kconfig`, and `drivers/base/regmap/Kconfig`.

## Control flow
- As a Kconfig file, “control flow” is menu and dependency flow:
  - base symbols define whether subsystems like the auxiliary bus or generic NUMA code are even compiled,
  - dependent symbols expose additional runtime features such as `auxiliary_sysfs.o` or `devtmpfs`,
  - sourced child Kconfig files expand the menu below the driver-core umbrella.

## Dependencies
- Relies on the Kconfig language and global symbols such as `MODULES`, `DEBUG_KERNEL`, `NUMA`, `PM`, `KUNIT`, `ACPI`, and `EXPERT`.
- Feeds directly into `drivers/base/Makefile` conditionals and `#ifdef` blocks throughout the listed C files.

## Integration points
- `CONFIG_AUXILIARY_BUS` controls whether the auxiliary bus infrastructure in `auxiliary.c`, `auxiliary_sysfs.c`, and `base.h` is present.
- `CONFIG_GENERIC_ARCH_TOPOLOGY` and `CONFIG_GENERIC_ARCH_NUMA` select the compilation of `arch_topology.c` and `arch_numa.c`.
- Debug/testing symbols affect instrumentation or behavior in the broader driver core.

## Risks
- Some options materially change boot behavior or probe ordering (`DEVTMPFS_MOUNT`, deferred probe timeout settings, fw_devlink behavior).
- Enabling unstable test options like `DEBUG_TEST_DRIVER_REMOVE` can intentionally stress driver remove/probe paths.
- Because this is a central menu, symbol changes here have wide cross-subsystem consequences.

## Test/build signals
- This file is itself the primary build signal source for the listed `drivers/base` objects.
- Symbols here determine whether corresponding objects appear in `drivers/base/Makefile` and whether inline stubs in `base.h` are used.
