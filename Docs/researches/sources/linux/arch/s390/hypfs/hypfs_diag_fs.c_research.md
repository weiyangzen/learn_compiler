# Research: sources/linux/arch/s390/hypfs/hypfs_diag_fs.c

## Purpose
Builds the directory-style hypfs view for LPAR environments using DIAG 0x204 timing data and DIAG 0x224 CPU type names. The file translates multiple hardware record layouts into a stable set of text files under `systems`, `cpus`, and `hyp`.

## Important APIs/Data Structures
- `struct dentry`: named data layout or tagged type defined here and consumed by other s390 code.
- `diag224_idx2name()`: visible helper or internal step that shapes how callers use this file.
- `sizeof()`: visible helper or internal step that shapes how callers use this file.
- `EBCASC()`: visible helper or internal step that shapes how callers use this file.
- `strim()`: visible helper or internal step that shapes how callers use this file.
- `PTR_ERR()`: visible helper or internal step that shapes how callers use this file.
- `cpu_info__lp_time()`: visible helper or internal step that shapes how callers use this file.
- `pr_fmt`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
The file has two phases. Initialization on LPAR calls `diag224_get_name_table()` once so later filesystem builds can map CPU type indexes to strings. Tree creation enters at `hypfs_diag_create_files()`: it allocates a DIAG 204 buffer, stores the hypervisor snapshot, walks the info block header, iterates partitions with `hypfs_create_lpar_files()`, then optionally appends physical CPU data when `DIAG204_LPAR_PHYS_FLG` is present. Small getter helpers abstract the simple vs extended DIAG 204 layouts so the tree-building logic can be linear instead of format-specific.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/errno.h>`, `<linux/slab.h>`, `<linux/string.h>`, `<linux/vmalloc.h>`, `<linux/mm.h>`, `<asm/machine.h>`, `<asm/diag.h>`.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- The pointer-walking parser trusts DIAG 204 layout sizes and counts; malformed or changed firmware records would misalign the walk.
- CPU type names depend on a separately populated DIAG 224 table, so init/exit ordering matters.
- Most helpers return immediate errors without rollback, leaving the higher-level updater responsible for deleting partial trees.

## Test/Build Signals
No file-local tests are defined here. Confidence comes from successful s390 builds plus exercising the owning subsystem on real or emulated hardware; failures usually surface as init-time errors, bad exported filesystem content, or wrong low-level instruction behavior.
