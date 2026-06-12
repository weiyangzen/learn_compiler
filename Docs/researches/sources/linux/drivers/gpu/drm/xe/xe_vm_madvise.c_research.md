# Research: sources/linux/drivers/gpu/drm/xe/xe_vm_madvise.c

## Purpose
`xe_vm_madvise.c` implements the Xe MADVISE ioctl for changing memory attributes on VM ranges. It can update preferred memory location, atomic access policy, PAT index, and per-VMA purgeable state, then invalidate affected GPU mappings.

## Important APIs/data structures
- Main entry point is `xe_vm_madvise_ioctl()`.
- Local range collection state is `struct xe_vmas_in_madvise_range`, which records VMAs, count, and whether BO or SVM/userptr VMAs are present.
- `struct xe_madvise_details` carries a resolved `drm_pagemap`, purge result flag, and retained userspace pointer.
- Attribute handlers are `madvise_preferred_mem_loc()`, `madvise_atomic()`, `madvise_pat_index()`, and `madvise_purgeable()`, selected through `madvise_funcs[]`.
- Invalidation helpers include `xe_zap_ptes_in_madvise_range()` and `xe_vm_invalidate_madvise_range()`.

## Control flow
- The ioctl looks up the VM, validates alignment/type/reserved fields, validates purge retained pointer initialization, flushes SVM operations, and takes `vm->lock` write mode.
- It initializes optional details such as a target pagemap, calls `xe_vm_alloc_madvise_vma()` to split/normalize VMAs for the advised range, and collects overlapping VMAs with `get_vmas()`.
- PAT and atomic requests perform extra coherency/security and BO placement checks.
- BO VMAs are locked with `drm_exec`; SVM/userptr VMAs take the SVM notifier lock.
- The selected madvise handler updates attributes and sets each VMA's `skip_invalidation` flag. The invalidation pass zaps PTEs for changed BO/userptr/SVM mappings, submits tile-mask TLB invalidation, waits for completion, releases locks, and optionally writes purge retention status back to userspace.

## Dependencies
- Uses DRM GPUVM range iteration, DRM exec, `drm_pagemap`, PAT/coherency helpers, BO madvise/purge helpers, SVM range zapping, page-table zapping, TLB invalidation, user copy helpers, and VM helpers from `xe_vm.h`.
- UAPI comes from `drm_xe_madvise` and memory attribute constants in `drm/xe_drm.h`.

## Integration points
- Extends VM memory attributes consumed by bind, fault, prefetch, migration, PTE encoding, and BO purge logic.
- Calls `xe_vm_alloc_madvise_vma()` in `xe_vm.c` to split VMAs so the advised range has its own VMA attributes.
- Purgeable state integrates with BO willneed holder accounting and later shrinker/purge behavior.

## Risks
- Attribute updates and invalidation must stay atomic with respect to BO locks, SVM notifier lock, and `vm->lock`; missed locking can expose stale PTEs.
- PAT coherency validation is security-sensitive for iGPU CPU-cached memory, imported dma-bufs, userptrs, and L2-flush-optimized devices.
- Pagemap placement advice rejects foreign owners without connectivity; incorrect checks could allow invalid peer migration.
- Purgeable state intentionally skips immediate PTE zaps for DONTNEED; this depends on BO move/shrinker paths zapping before freeing storage.
- Retained pointer is written after lock release, so the saved detail state must remain valid.

## Test/build signals
- Relies on `XE_IOCTL_DBG`, `XE_WARN_ON`, `xe_assert`, and lockdep assertions.
- Behavior varies with `CONFIG_DRM_XE_PAGEMAP`, GPUSVM/SVM support, dGPU vs iGPU, PAT table contents, and platform atomic capabilities.
