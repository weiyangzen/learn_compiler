# Research: sources/linux/drivers/gpu/drm/xe/xe_vm.c

## Purpose
`xe_vm.c` is the core implementation of Xe GPU virtual memory objects. It creates and destroys VMs, owns VM bind/unbind/prefetch ioctls, creates and tears down VMAs, drives page-table update jobs, supports compute-mode rebind with preempt fences, records VM page-fault metadata, invalidates mappings, and exposes snapshot/property helpers for diagnostics.

## Important APIs/data structures
- Public VM lifecycle/ioctl entry points include `xe_vm_create()`, `xe_vm_close_and_put()`, `xe_vm_lookup()`, `xe_vm_create_ioctl()`, `xe_vm_destroy_ioctl()`, `xe_vm_bind_ioctl()`, `xe_vm_query_vmas_attrs_ioctl()`, and `xe_vm_get_property_ioctl()`.
- Bind/rebind helpers include `xe_vm_rebind()`, `xe_vma_rebind()`, `xe_vm_range_rebind()`, `xe_vm_range_unbind()`, `xe_vm_bind_kernel_bo()`, `xe_vm_validate_rebind()`, `xe_vm_invalidate_vma_submit()`, and `xe_vm_invalidate_vma()`.
- Main state types are defined in `xe_vm_types.h`: `struct xe_vm`, `struct xe_vma`, `struct xe_vma_mem_attr`, `struct xe_vma_op`, and `struct xe_vma_ops`.
- `gpuvm_ops` plugs Xe into DRM GPUVM with `op_alloc`, `vm_bo_validate`, and `vm_free`; `xelp_pt_ops` provides page-table encoding callbacks.
- VMAs track `tile_mask`, `tile_present`, `tile_invalidated`, user fences, memory attributes, and BO/userptr/null/cpu-address-mirror classification.

## Control flow
- VM creation initializes locks, SVM state, GPUVM reservation object, page-table roots per tile, optional scratch page tables, default bind queues, optional ASID, and LR/preempt worker state.
- VM close first marks `vm->size = 0`, clears page tables/TLBs when possible, flushes compute rebind work, kills bind queues, destroys all GPUVA mappings, releases ASID and fault entries, then drops the final GPUVM reference.
- Bind ioctl validates uAPI flags, PAT/coherency, BO handles, sync entries, VM range bounds, and optional VM bind queue. It then builds DRM GPUVA ops, parses them into Xe VMA ops, commits GPUVA state, allocates page-table op arrays, optionally prefetches SVM ranges, runs page-table updates, signals syncs, and unwinds committed GPUVA/VMA state on failure.
- Page-table execution chooses per-tile bind queues, prepares tile update ops, runs `xe_pt_update_ops_run()`, collects bind and TLB invalidation fences into a `dma_fence_array`, and aborts prepared ops on error.
- Compute-mode rebind worker pins invalidated userptrs, validates evicted BOs, waits existing preempt fences, allocates new preempt fences, rebinds VMAs, waits kernel slots, resumes queues, and bans the VM on unrecoverable worker errors.
- Fault/property paths store bounded fault entries, translate fault fields to uAPI, and copy requested fault arrays to userspace.
- Snapshot capture records dumpable VMAs under `snap_mutex`, later reads BO/userptr data, prints ASCII85 coredump data, and frees retained BO/mm/data references.

## Dependencies
- DRM GPUVM/GPUSVM, DRM exec, GEM, dma-resv, dma-fence arrays, TTM, MMU/userptr, PCI-derived device properties, and Xe subsystems for BOs, exec queues, page tables, migration, PAT, PXP, SVM, syncs, TLB invalidation, power management, SR-IOV, tiles, tracing, and workaround checks.
- UAPI contracts come from `uapi/drm/xe_drm.h` for VM create/bind/query/property flags and structs.

## Integration points
- Called from DRM ioctl dispatch for VM create/destroy/bind/query/property and from kernel internal paths that need kernel BO binds, page-fault rebind, SVM range map/unmap, protected-content validation, or diagnostic snapshots.
- Cooperates with `xe_vm_madvise.c` through memory attributes and `xe_vm_alloc_madvise_vma()`.
- Feeds page-table changes to `xe_pt.c` and TLB invalidation to `xe_tlb_inval`.
- Coordinates with exec queues for bind engines, compute-mode preempt fences, context TLB invalidation tracking, and user-fence timeline values.

## Risks
- Lock ordering is subtle: VM rwsem, VM dma-resv, external BO dma-resv, SVM notifier lock, snap mutex, and exec-queue lock are combined in several paths.
- Bind parsing commits GPUVA state before page-table execution, so unwind correctness is critical for MAP/UNMAP/REMAP and partial remap skip optimizations.
- Userptr and fault-mode paths rely on notifier sequence checks and opportunistic `tile_present`/`tile_invalidated` reads; missing barriers or locks could expose stale GPU mappings.
- PAT/coherency/compression validation is platform-sensitive and security-sensitive, especially for imported dma-bufs, userptrs, CPU-address-mirror VMAs, and L2 flush optimized devices.
- Compute rebind worker errors can ban the VM; suspend/resume and SR-IOV migration add retry and nonblocking constraints.
- Purged/DONTNEED BO semantics require MAP/PREFETCH/REMAP differences to remain consistent with madvise.

## Test/build signals
- Uses `ALLOW_ERROR_INJECTION()` on several paths and `TEST_VM_OPS_ERROR` fault injection under debug builds.
- Exports some functions for KUnit indirectly via visibility macros in included headers; this file has many `XE_WARN_ON`, `xe_assert`, lockdep, and trace hooks.
- Build requires generated workaround headers and DRM/Xe subsystems enabled; GPUSVM, pagemap, debug VM, and SR-IOV conditionals change behavior.
