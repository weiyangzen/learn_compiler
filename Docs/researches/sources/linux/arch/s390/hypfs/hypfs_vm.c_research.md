# Research: sources/linux/arch/s390/hypfs/hypfs_vm.c

## Purpose
Owns the raw z/VM DIAG 0x2fc interaction used to obtain per-guest accounting records. It probes which guest selector works, executes the diagnose call, and wraps the returned records in a binary hypfs header for userspace consumers.

## Important APIs/Data Structures
- `struct diag2fc_parm_list`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct dbfs_d2fc_hdr`: named data layout or tagged type defined here and consumed by other s390 code.
- `union tod_clock`: named data layout or tagged type defined here and consumed by other s390 code.
- `struct dbfs_d2fc`: named data layout or tagged type defined here and consumed by other s390 code.
- `memcpy()`: visible helper or internal step that shapes how callers use this file.
- `ASCEBC()`: visible helper or internal step that shapes how callers use this file.
- `diag_stat_inc()`: visible helper or internal step that shapes how callers use this file.
- `ERR_PTR()`: visible helper or internal step that shapes how callers use this file.

## Control Flow
`hypfs_vm_init()` is a probe step: on z/VM it tests whether querying all guests or only the local guest succeeds and stores the selector in `diag2fc_guest_query`. Actual collection happens in `diag2fc_store()`, which first asks the hypervisor for the required size, allocates `vmalloc()` storage with room for an optional header, retries until a full second call succeeds, and computes the guest count from record size. `dbfs_diag2fc_create()` then stamps the synthetic header and publishes the payload through the dbfs file registration.

## Dependencies
- Direct includes: `<linux/types.h>`, `<linux/errno.h>`, `<linux/string.h>`, `<linux/vmalloc.h>`, `<asm/extable.h>`, `<asm/machine.h>`, `<asm/diag.h>`, `<asm/ebcdic.h>`.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- The two-phase size/query loop can spin until the hypervisor data stabilizes; a rapidly changing environment increases retry cost.
- The code interprets both `rc == 0` and `rc == -2` as valid diagnose outcomes and derives the real result from residual count semantics.
- The active guest selector is global state, so init must run before any tree build or dbfs read uses it.

## Test/Build Signals
No file-local tests are defined here. Confidence comes from successful s390 builds plus exercising the owning subsystem on real or emulated hardware; failures usually surface as init-time errors, bad exported filesystem content, or wrong low-level instruction behavior.
