# Research: sources/linux/arch/s390/hypfs/hypfs_vm_fs.c

## Purpose
Projects z/VM DIAG 0x2fc guest records into the human-readable hypfs tree. Each guest becomes a directory with CPU, memory, and sampling attributes derived from the packed binary record.

## Important APIs/Data Structures
- `struct diag2fc_data`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct dentry`: named data layout or tagged type defined here and consumed by other s390 code.
- `memcpy()`: visible helper or internal step that shapes how callers use this file.
- `EBCASC()`: visible helper or internal step that shapes how callers use this file.
- `strim()`: visible helper or internal step that shapes how callers use this file.
- `PTR_ERR()`: visible helper or internal step that shapes how callers use this file.
- `ATTRIBUTE()`: visible helper or internal step that shapes how callers use this file.
- `diag2fc_free()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
`hypfs_vm_create_files()` asks `diag2fc_store()` for the current guest table, creates top-level `hyp`, `cpus`, and `systems` directories, and then loops over every `struct diag2fc_data` record. `hypfs_vm_create_guest()` converts the guest name from EBCDIC, decodes flag bits into capped/dedicated state, and emits grouped attributes for CPU counters, memory limits, and sampling statistics. Error handling is immediate: any failed directory or attribute creation aborts the build and frees the snapshot buffer.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/errno.h>`, `<linux/string.h>`, `<linux/vmalloc.h>`, `<asm/extable.h>`, `<asm/diag.h>`, `<asm/ebcdic.h>`, `<asm/timex.h>`.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- Guest names and counters come directly from hypervisor records, so any format drift would surface as misleading filesystem content.
- The file reuses the first guest record to publish host-wide logical CPU count; if record ordering changed, that assumption would need review.
- A mid-build allocation failure leaves cleanup to the caller through the enclosing hypfs regeneration logic.

## Test/Build Signals
No file-local tests are defined here. Confidence comes from successful s390 builds plus exercising the owning subsystem on real or emulated hardware; failures usually surface as init-time errors, bad exported filesystem content, or wrong low-level instruction behavior.
