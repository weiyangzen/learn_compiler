# Research: sources/linux/arch/x86/kernel/kdebugfs.c

## Purpose
This file creates x86-specific debugfs state under `/sys/kernel/debug/x86`, with an optional boot-parameter inspection tree that exposes raw `boot_params` contents and chained setup-data payloads for debugging early boot handoff.

## Important APIs/data structures
- `struct dentry *arch_debugfs_dir`: exported root debugfs directory for x86-specific entries.
- `struct setup_data_node`: tracks a setup-data payload’s physical address, type, and length for debugfs access.
- `setup_data_read()`: file read handler that remaps physical setup-data ranges and copies them to userspace.
- `create_setup_data_nodes()`: walks `boot_params.hdr.setup_data` and creates per-node debugfs directories.
- `boot_params_kdebugfs_init()` / `arch_kdebugfs_init()`: initcall entry points.

## Control flow
`arch_kdebugfs_init()` creates the top-level `x86` debugfs directory and, if `CONFIG_DEBUG_BOOT_PARAMS` is enabled, delegates to `boot_params_kdebugfs_init()`. That helper creates a `boot_params` subdirectory with a `version` scalar and a `data` blob for the whole `boot_params` struct, then calls `create_setup_data_nodes()`. The setup-data walker traverses the linked list in `boot_params.hdr.setup_data`, remaps each header, handles `SETUP_INDIRECT` records specially, stores the resolved address/type/length in an allocated node, and creates a numbered directory with `type` and `data` files.

## Dependencies
- debugfs directory/file/blob helpers.
- Physical memory remapping via `memremap()` / `memunmap()`.
- Boot protocol structures from `asm/setup.h`.
- Optional `CONFIG_DEBUG_BOOT_PARAMS`.

## Integration points
- `arch_debugfs_dir` is used by other x86 files such as `itmt.c` to publish architecture-specific debugfs entries.
- Exposes raw boot handoff structures for early-boot diagnostics, especially around custom setup-data producers.

## Risks
- The code trusts setup-data lengths enough to remap them for debugging; malformed firmware data could still produce odd visibility or allocation failures.
- Error handling removes the whole subtree if a node creation step fails, so partial debug visibility is not preserved.
- `setup_data_node` allocations are not explicitly freed per node here; lifetime is effectively tied to debugfs entries for the boot duration.

## Test/build signals
- `arch_initcall(arch_kdebugfs_init)` should create `/sys/kernel/debug/x86`.
- With `CONFIG_DEBUG_BOOT_PARAMS`, the `boot_params` tree and numbered `setup_data` children are expected.
- Readability of `type` and `data` files is the main runtime validation path.
