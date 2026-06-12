# Research: sources/linux/drivers/of/fdt.c

## Purpose
`fdt.c` handles flattened Device Tree blobs during early boot and converts them into the live `struct device_node` tree. It also scans boot-critical properties for memory, initrd, crash dump, command line, entropy seeds, usable memory ranges, kexec handover metadata, and raw FDT sysfs exposure.

## Important APIs/Data Structures
- Flat-tree setup: `early_init_dt_verify()`, `early_init_dt_scan()`, `early_init_dt_scan_nodes()`.
- Unflattening: `__unflatten_device_tree()`, `of_fdt_unflatten_tree()`, `unflatten_device_tree()`, `unflatten_and_copy_device_tree()`.
- Flat scanning: `of_scan_flat_dt()`, `of_scan_flat_dt_subnodes()`, `of_get_flat_dt_subnode_by_name()`, `of_get_flat_dt_prop()`.
- Flat helpers: `of_fdt_limit_memory()`, `of_fdt_device_is_available()`, `of_flat_dt_get_addr_size_prop()`, `of_flat_dt_get_addr_size()`, `of_flat_dt_read_addr_size()`, `of_flat_dt_is_compatible()`, `of_get_flat_dt_phandle()`, `of_flat_dt_match_machine()`.
- Boot globals: `initial_boot_params`, `initial_boot_params_pa`, `dt_root_addr_cells`, `dt_root_size_cells`, and internal `of_fdt_crc32`.

## Control Flow
Early boot calls `early_init_dt_verify()` to validate the blob, store virtual and physical addresses, compute a CRC, and read root cell counts. `early_init_dt_scan_nodes()` then parses `/chosen`, memory nodes, usable memory range, and kexec handover metadata while the tree is still flat. Memory scanning walks root subnodes with `device_type = "memory"`, prefers `linux,usable-memory` over `reg`, calls the weak `early_init_dt_add_memory_arch()`, and marks hotplug memory where requested.

Unflattening performs two passes. The dry run computes allocation size by walking FDT nodes and properties; the second pass allocates `device_node` and `property` objects from an allocator, stores property pointers into the original blob, fixes missing `name` properties, links parent/child/sibling pointers, and reverses child lists to preserve DTS order. `unflatten_device_tree()` also scans reserved memory late, supplies an empty root DTB if firmware provided none, calls `of_alias_scan()`, and initializes unittest overlay base data when configured.

## Dependencies
The file depends on libfdt, memblock, initrd globals, crash dump state, random/entropy APIs, sysfs/debugfs, serial earlycon tables, kexec handover support, architecture setup/page helpers, and private OF hooks for reserved memory and aliases.

## Integration Points
Architecture early boot supplies the FDT pointer and may override `early_init_dt_add_memory_arch()`. Reserved-memory code is invoked before and during unflattening. Machine selection uses compatible matching from the flat blob. Console code can use `early_init_dt_scan_chosen_stdout()` before the live tree exists. Later sysfs exposes the raw FDT only if the stored CRC still matches.

## Risks
This file runs very early, so allocation, address conversion, and global state assumptions are constrained. The unflattened properties point into the FDT blob, so blob lifetime matters. The FDT depth limit is fixed at 64. CRC protection prevents exporting a modified raw FDT, but intentional mutations such as clearing `rng-seed` update the CRC. Root cell defaults affect all early address parsing. Memory parsing must reject invalid ranges and align around page boundaries in the weak architecture helper.

## Test/Build Signals
KUnit tests in `of_test.c` check root population when `CONFIG_OF_EARLY_FLATTREE` is enabled. Boot logs from memory scanning, `/chosen` parsing, machine matching, raw FDT CRC failure, and unflattening warnings are the main runtime signals. Build coverage varies heavily with `CONFIG_OF_EARLY_FLATTREE`, `CONFIG_SERIAL_EARLYCON`, `CONFIG_SYSFS`, crash-dump, initrd, random, and kexec-handover options.
