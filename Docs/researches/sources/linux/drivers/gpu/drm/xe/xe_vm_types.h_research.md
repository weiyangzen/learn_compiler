# Research: sources/linux/drivers/gpu/drm/xe/xe_vm_types.h

## Purpose
`xe_vm_types.h` defines the persistent data structures and flags used by the Xe VM subsystem, including VMA metadata, VM state, fault entries, and parsed VMA operation records.

## Important APIs/data structures
- VMA flags extend DRM GPUVA user bits: read-only, destroyed, atomic PTE bit, PTE size markers, dumpable, system allocator/CPU mirror, and madvise autoreset.
- `struct xe_vma_mem_attr` stores preferred location, optional reference-counted `drm_pagemap`, atomic access, default/current PAT index, and purgeable state.
- `struct xe_vma` embeds `drm_gpuva` and tracks rebind/destroy list membership, async destroy callback/work, tile masks, invalidation state, user fence, skip invalidation flag, and memory attributes.
- `struct xe_userptr_vma` subclasses `xe_vma` with `struct xe_userptr`.
- `struct xe_vm` embeds `drm_gpuvm`, SVM/GPUSVM state, bind queues, LRU bulk move state, page-table roots/scratch tables, locks, rebind lists, preempt state, exec queue tracking, USM ASID/last fault cache, fault list, validation task/exec state, TLB flush state, and file owner.
- `struct xe_vma_op` and `struct xe_vma_ops` represent parsed bind/remap/unmap/prefetch/range operations plus per-tile page-table update arrays.

## Control flow
- This header is declarative, but its fields drive control flow in `xe_vm.c`: bind parsing fills `xe_vma_op`, execution consumes `xe_vma_ops`, rebind uses `combined_links.rebind`, close uses `combined_links.destroy`, and SVM/fault paths use ASID and range metadata.
- Operation flags mark committed map/remap pieces so unwind can reverse partially committed GPUVA state.
- VM flags control mode selection: 64K alignment, long-running mode, migration VM, scratch page, fault mode, banned state, tile id, GSC VM, and no-overcommit behavior.

## Dependencies
- Includes DRM GPUSVM/GPUVM/pagemap utility headers, dma-resv, kref, MMU notifier, scatterlist, and Xe device/page-table/range-fence/TLB/userptr types.
- Debug builds define `TEST_VM_OPS_ERROR` and bind error-injection constants used by `xe_vm.c`.

## Integration points
- Central type contract for VM, SVM, page-table, BO, exec, madvise, eviction, TLB invalidation, snapshot, and fault handling code.
- `xe_vm.h` wraps many fields with inline accessors and locking assertions.

## Risks
- Field locking rules are nuanced: tile masks, rebind list, validation task state, fault list, and GPUVA tree each have different lock requirements.
- `struct xe_vma_mem_attr` contains a reference-counted pagemap pointer; copies and destruction must maintain refcounts.
- `combined_links` union is safe only when rebind and destroy list membership are mutually exclusive.
- Adding VMA flags must not collide with DRM GPUVA user bits or existing encoded semantics.

## Test/build signals
- Compile-time behavior changes under `CONFIG_DRM_XE_DEBUG` and `CONFIG_DRM_XE_PAGEMAP`.
- Structure comments document lock expectations used by lockdep assertions in implementation files.
