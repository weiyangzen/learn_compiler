# Research: sources/linux/drivers/opp/Makefile

## Purpose
This Makefile selects the object files that implement the OPP framework and optional OPP integrations.

## Important APIs/data structures
The key make assignments are `ccflags-$(CONFIG_DEBUG_DRIVER) := -DDEBUG`, `obj-y += core.o cpu.o`, `obj-$(CONFIG_OF) += of.o`, `obj-$(CONFIG_DEBUG_FS) += debugfs.o`, and `obj-$(CONFIG_ARM_TI_CPUFREQ) += ti-opp-supply.o`.

## Control flow
The build always includes `core.o` and `cpu.o` when this directory is built. It adds OF-backed OPP parsing when `CONFIG_OF` is enabled, debugfs support when `CONFIG_DEBUG_FS` is enabled, and TI supply handling when `CONFIG_ARM_TI_CPUFREQ` is enabled. `CONFIG_DEBUG_DRIVER` adds `-DDEBUG` to compilation flags for this directory.

## Dependencies
The file depends on the surrounding kernel build deciding to descend into `drivers/opp`. Optional object inclusion depends on `CONFIG_OF`, `CONFIG_DEBUG_FS`, `CONFIG_ARM_TI_CPUFREQ`, and `CONFIG_DEBUG_DRIVER`.

## Integration points
`core.o` and `cpu.o` provide the baseline OPP framework. `of.o` integrates OPP tables with devicetree data. `debugfs.o` exposes debug inspection. `ti-opp-supply.o` integrates TI-specific CPU frequency supply behavior.

## Risks
Because `core.o` and `cpu.o` are unconditional within this directory, directory inclusion must be controlled correctly by parent build logic. Optional objects need matching configuration dependencies in code and headers; otherwise enabling an object can expose missing symbol or subsystem dependencies.

## Test/build signals
The main signal is the object list produced for each configuration. A build with `CONFIG_OF` should compile `of.o`; a debugfs build should compile `debugfs.o`; TI CPUFreq builds should compile `ti-opp-supply.o`; and `CONFIG_DEBUG_DRIVER` should define `DEBUG` for OPP sources.
