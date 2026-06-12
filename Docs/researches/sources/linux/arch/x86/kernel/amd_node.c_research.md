# Research: sources/linux/arch/x86/kernel/amd_node.c

## Purpose
This file abstracts AMD node discovery on Zen-class systems and provides serialized SMN/HSMP register access, plus an optional debugfs frontend for manual register inspection and modification.

## Important APIs/Data Structures
- Public helpers: `amd_node_get_func()`, `amd_smn_read()`, `amd_smn_write()`, and `amd_smn_hsmp_rdwr()`.
- Internal state: `amd_roots`, `smn_mutex`, `smn_exclusive`, and optional debugfs state `debug_node`/`debug_address`.
- SMN index/data register pairs are encoded by `SMN_INDEX_OFFSET`/`SMN_DATA_OFFSET` and `HSMP_INDEX_OFFSET`/`HSMP_DATA_OFFSET`.

## Control Flow
- `amd_smn_init()` is the main initializer. On Zen systems it walks AMD/Hygon host bridges, reserves their PCI config space exclusively, counts roots, allocates the per-node root array, associates one root per node, optionally creates debugfs files, and finally sets `smn_exclusive = true`.
- `__amd_smn_rw()` is the common access engine: validate node and root availability, reject access before exclusive ownership is established, lock `smn_mutex`, write the SMN/HSMP index register, then perform the requested data read or write.
- `amd_smn_read()` wraps the common helper and converts `PCI_POSSIBLE_ERROR()` reads into `-ENODEV`.
- The debugfs file operations simply parse node/address/value input and call the exported SMN helpers; writes taint the kernel as out-of-spec.

## Dependencies
- PCI host bridge enumeration and config-space access.
- Node counts from `amd_num_nodes()`, Zen feature gating, and `arch_debugfs_dir`.

## Integration Points
- `amd_nb.c` uses `amd_node_get_func()` for legacy northbridge-style function discovery.
- Any subsystem that needs SMN or HSMP register access on Zen nodes can use the exported helpers instead of open-coding PCI index/data transactions.
- The optional `amd_smn` debugfs tree is a manual integration surface for platform diagnostics.

## Risks
- The file explicitly notes that successful SMN writes are not fully verifiable here; callers must validate semantics themselves.
- `roots_per_node = num_roots / num_nodes` assumes an even-enough root distribution.
- Exclusive PCI config reservation can fail if another consumer already owns the region.
- Debugfs writes can change undocumented or dangerous registers and intentionally taint the kernel.

## Test/Build Signals
- `fs_initcall(amd_smn_init)` enables setup after PCI probing.
- `__setup("amd_smn_debugfs_enable", ...)` gates the debugfs frontend.
- Exported symbols and warning logs are the main signals; there are no dedicated selftests.
