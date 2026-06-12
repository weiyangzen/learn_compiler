# Research: sources/linux/drivers/base/Makefile

## Purpose
Builds the `drivers/base` portion of the Linux driver core by listing always-built objects, feature-conditional objects, subdirectories, and debug/tracing compiler flags.

## Important APIs/data structures
- Core make variables `obj-y`, `obj-$(CONFIG_...)`, `ccflags-$(CONFIG_DEBUG_DRIVER)`, and `CFLAGS_trace.o`.
- Conditional objects directly relevant to the scoped files:
  - `obj-$(CONFIG_AUXILIARY_BUS) += auxiliary.o`
  - `obj-$(CONFIG_AUXILIARY_BUS) += auxiliary_sysfs.o` under `CONFIG_SYSFS && CONFIG_MODULES`
  - `obj-$(CONFIG_GENERIC_ARCH_TOPOLOGY) += arch_topology.o`
  - `obj-$(CONFIG_GENERIC_ARCH_NUMA) += arch_numa.o`
  - `obj-y += attribute_container.o`

## Control flow
- Static `obj-y` lines guarantee always-built pieces of the driver core.
- Feature-gated `obj-$(CONFIG_...)` lines decide whether auxiliary bus, generic topology, generic NUMA, and other optional subsystems participate in the build.
- The `ifeq ($(CONFIG_SYSFS),y)` block further refines inclusion of sysfs-related pieces such as `auxiliary_sysfs.o`.

## Dependencies
- Driven entirely by Kconfig symbols, especially those declared in `drivers/base/Kconfig`.
- Connects to the kernel build system’s standard object aggregation semantics.

## Integration points
- This file is the link between Kconfig policy and the actual compiled driver-core object set.
- Debug flags here (`-DDEBUG`) affect codepaths guarded by `pr_debug()` or `#ifdef DEBUG`.

## Risks
- Conditional compilation can hide runtime assumptions: for example, `auxiliary_sysfs.o` exists only when both `SYSFS` and `MODULES` are enabled.
- Build-order or presence issues are subtle because many `base.h` interfaces have stubbed-out fallbacks when features are disabled.

## Test/build signals
- The Makefile itself is the primary build signal for whether each scoped `drivers/base` source turns into an object.
- `CFLAGS_trace.o := -I$(src)` is a concrete sign that tracing code in this directory depends on local header resolution.
