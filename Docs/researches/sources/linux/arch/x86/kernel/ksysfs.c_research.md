# Research: sources/linux/arch/x86/kernel/ksysfs.c

## Purpose
This file exposes x86 boot parameter and setup-data state through sysfs under `/sys/kernel/boot_params`. It mirrors the debug-oriented information from `kdebugfs.c` in a sysfs-friendly form using attributes and binary attributes.

## Important APIs/data structures
- `version_show()`: exposes `boot_params.hdr.version`.
- `boot_params_data_attr`: binary attribute for raw `boot_params`.
- Setup-data walkers:
  - `kobj_to_setup_data_nr()`
  - `get_setup_data_paddr()`
  - `get_setup_data_size()`
  - `type_show()`
  - `setup_data_data_read()`
- Object creation helpers: `create_setup_data_node()`, `create_setup_data_nodes()`.
- `boot_params_ksysfs_init()`: arch initcall entry point.

## Control flow
`boot_params_ksysfs_init()` creates a `boot_params` kobject under `kernel_kobj`, attaches a group containing the `version` attribute and raw `data` bin attribute, and then builds a `setup_data` subdirectory if any setup-data records exist. Each setup-data node is numbered by list position, and reads of `type` or `data` lazily walk the original linked list in `boot_params.hdr.setup_data`, remapping headers and handling `SETUP_INDIRECT` records specially to expose the effective type and payload contents.

## Dependencies
- Sysfs/kobject infrastructure.
- Physical memory remapping with `memremap()` / `memunmap()`.
- Boot setup-data structures from `asm/setup.h`.
- `arch_initcall`.

## Integration points
- Provides userspace visibility into early boot metadata without requiring debugfs.
- Shares conceptual coverage with `kdebugfs.c`, but through sysfs groups and kobjects instead of dentry trees.

## Risks
- `data_attr.size` is a global mutable bin-attribute field reused while creating nodes; that is acceptable during init but would be risky in a dynamic context.
- Malformed setup-data chains can lead to read errors or odd sysfs contents.
- Partial init failures remove the created kobjects/groups, so consumers either get the whole tree or nothing.

## Test/build signals
- `arch_initcall(boot_params_ksysfs_init)` should create `/sys/kernel/boot_params`.
- Presence of `version`, `data`, and numbered `setup_data` children is the main runtime signal.
- Reading raw setup-data payloads without faulting validates the remap logic.
