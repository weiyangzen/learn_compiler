# Research: sources/linux/arch/mips/kernel/prom.c

## Purpose
This file provides MIPS device-tree and machine-name plumbing. It stores a printable machine name, initializes early DT scanning, and offers helpers to populate OF platform devices from the flattened tree.

## Important APIs/data structures
- `mips_set_machine_name()` and `mips_get_machine_name()`: setter/getter around the static machine-name buffer.
- `__dt_setup_arch(void *bph)`: early flat-DT scan and machine-name extraction.
- `__dt_register_buses(const char *bus0, const char *bus1)`: helper for OF platform population.
- `device_tree_init()`: weak hook that defaults to `unflatten_and_copy_device_tree()`.

## Control flow
Early boot code may call `__dt_setup_arch()` with the boot parameter handle; if DT scanning succeeds, the machine name is taken from the flat tree and recorded. Later, `device_tree_init()` materializes the live tree, and `__dt_register_buses()` builds a small compatible-match table and invokes `of_platform_populate()` to instantiate matching bus devices.

## Dependencies
The file depends on OF/flat-DT support, memblock-era early DT scan helpers, and generic OF platform population. It also updates architecture-wide diagnostics through `dump_stack_set_arch_desc()`.

## Integration points
It integrates with early architecture setup, `/proc/cpuinfo` machine-name display, and any board code using the weak DT hooks. The weak default functions also make it a customization point for platform-specific DT handling.

## Risks
The logic is small, but it is early-boot critical. Bad DT pointers or missing population calls can leave the machine name unset or the OF platform tree uninstantiated. The two-string bus registration helper also assumes callers know the compatible names that should seed population.

## Test/build signals
Build success depends on `CONFIG_USE_OF` and OF symbols lining up. Runtime signals are boot logs showing the machine name, successful DT-based command-line and device discovery, and panics from `__dt_register_buses()` only when DT presence or population is genuinely broken.
