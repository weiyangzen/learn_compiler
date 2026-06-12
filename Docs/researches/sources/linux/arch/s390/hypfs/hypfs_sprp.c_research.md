# Research: sources/linux/arch/s390/hypfs/hypfs_sprp.c

## Purpose
Implements the Set Partition-Resource Parameter hypfs interface around DIAG 0x304. It supports both a read-style snapshot file and an ioctl path for privileged query/update operations backed by a single page of exchange data.

## Important APIs/Data Structures
- `union register_pair`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct hypfs_diag304`: named data layout or tagged type defined here and consumed by other s390 code.
- `diag_stat_inc()`: visible helper or internal step that shapes how callers use this file.
- `__hypfs_sprp_diag304()`: visible helper or internal step that shapes how callers use this file.
- `free_page()`: visible helper or internal step that shapes how callers use this file.
- `kfree()`: visible helper or internal step that shapes how callers use this file.
- `__hypfs_sprp_ioctl()`: visible helper or internal step that shapes how callers use this file.
- `hypfs_dbfs_create_file()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
Initialization registers the `diag_304` dbfs file only when `sclp.has_sprp` advertises support. Snapshot reads use `hypfs_sprp_create()`, which allocates a zeroed page and issues `DIAG304_QUERY_PRP`. Administrative writes route through `hypfs_sprp_ioctl()`: it verifies `CAP_SYS_ADMIN`, copies the user command block, validates arguments, optionally copies an input page for set-style commands, executes `hypfs_sprp_diag304()`, copies results back for query mode, and finally returns the updated control block to userspace.

## Dependencies
- Direct includes: `<linux/errno.h>`, `<linux/gfp.h>`, `<linux/string.h>`, `<linux/types.h>`, `<linux/uaccess.h>`, `<asm/diag.h>`, `<asm/sclp.h>`, `"hypfs.h"`.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- The ioctl path crosses a privileged userspace boundary and relies on strict argument validation plus `copy_{from,to}_user()` checks.
- Only one page of payload is supported, matching the current interface contract but constraining future hypervisor extensions.
- Return-code handling assumes `rc == 1` means query success for the snapshot path; platform behavior changes would need code changes.

## Test/Build Signals
No file-local tests are defined here. Confidence comes from successful s390 builds plus exercising the owning subsystem on real or emulated hardware; failures usually surface as init-time errors, bad exported filesystem content, or wrong low-level instruction behavior.
