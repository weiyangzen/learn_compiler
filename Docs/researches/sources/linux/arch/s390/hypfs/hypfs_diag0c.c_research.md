# Research: sources/linux/arch/s390/hypfs/hypfs_diag0c.c

## Purpose
Implements the hypfs binary file that snapshots DIAG 0x0c data for every online CPU on z/VM systems. The file packages a header plus an array of `struct hypfs_diag0c_entry` records gathered in real, DMA-capable storage because the diagnose call has alignment and addressing constraints.

## Important APIs/Data Structures
- `struct hypfs_diag0c_data`: named data layout or tagged type defined here and consumed by other s390 code.
- `diag0c()`: visible helper or internal step that shapes how callers use this file.
- `cpus_read_lock()`: visible helper or internal step that shapes how callers use this file.
- `for_each_online_cpu()`: visible helper or internal step that shapes how callers use this file.
- `on_each_cpu()`: visible helper or internal step that shapes how callers use this file.
- `kfree()`: visible helper or internal step that shapes how callers use this file.
- `cpus_read_unlock()`: visible helper or internal step that shapes how callers use this file.
- `DBFS_D0C_HDR_VERSION`: macro/constant that encodes policy, ABI, or instruction metadata from this file.

## Control Flow
The runtime path starts in `hypfs_diag0c_init()`, which only registers the file on z/VM. Reads trigger `dbfs_diag0c_create()`: it calls `diag0c_store()`, takes the CPU hotplug read lock, allocates a per-possible-CPU vector plus a packed result buffer, maps each online CPU to its output slot, and runs `diag0c_fn()` with `on_each_cpu()` so every processor executes `diag0c()` locally. The resulting header is timestamped with `store_tod_clock_ext()`. Teardown is symmetric through `hypfs_diag0c_exit()` and `dbfs_diag0c_free()`.

## Dependencies
- Direct includes: `<linux/slab.h>`, `<linux/cpu.h>`, `<asm/machine.h>`, `<asm/diag.h>`, `<asm/hypfs.h>`, `"hypfs.h"`.
- The implementation also depends on the unlisted local hypfs support layer (`hypfs.h` and, for DIAG 204 paths, `hypfs_diag.h`) for directory creation, dbfs registration, and machine-specific dispatch.

## Integration Points
This file plugs into the `s390_hypfs` mount/update flow. Depending on the file, it either registers a dbfs-backed binary snapshot, contributes tree-population helpers called from `inode.c`, or defines the shared layout used across those layers.

## Risks
- The DIAG 0x0c call requires 8-byte alignment and real/DMA-capable storage, so allocator changes could silently break the hypervisor contract.
- CPU hotplug races are managed with `cpus_read_lock()`, but the code still assumes the per-possible-CPU vector is correctly indexed for `on_each_cpu()` callbacks.
- A failed allocation aborts the whole snapshot; there is no partial-report fallback.

## Test/Build Signals
No file-local tests are defined here. Confidence comes from successful s390 builds plus exercising the owning subsystem on real or emulated hardware; failures usually surface as init-time errors, bad exported filesystem content, or wrong low-level instruction behavior.
