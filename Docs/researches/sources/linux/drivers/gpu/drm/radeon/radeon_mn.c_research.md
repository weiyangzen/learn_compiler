# Research: sources/linux/drivers/gpu/drm/radeon/radeon_mn.c

## Purpose
This file integrates Radeon userptr buffer objects with Linux MMU interval notifiers. It invalidates GPU mappings when the owning process's virtual memory range changes, forcing affected BOs back into CPU/system placement.

## Important APIs/data structures
- `radeon_mn_register(struct radeon_bo *bo, unsigned long addr)` inserts an `mmu_interval_notifier` for a BO-sized user address range in `current->mm`.
- `radeon_mn_unregister(struct radeon_bo *bo)` removes an active notifier.
- `radeon_mn_invalidate()` is the notifier callback stored in `radeon_mn_ops`.
- `struct radeon_bo::notifier` is the embedded interval notifier used for registration state.

## Control flow
Registration inserts the notifier and then calls `mmu_interval_read_begin()` as a minimal read-side marker. Invalidation checks whether the BO has a bound TTM backing; if not, it accepts the invalidation. Non-blockable invalidations return false so the MMU notifier core can retry in a blockable context. Blockable invalidation reserves the BO, waits for bookkeeping fences, changes placement to CPU domain, validates through TTM, unreserves, and returns true. Unregister is a no-op unless `bo->notifier.mm` is set.

## Dependencies
The file depends on Linux MMU notifier APIs, Radeon BO reserve/unreserve and placement helpers, TTM validation, DMA reservation waits, and userptr binding helpers from the Radeon TTM layer.

## Integration points
Userptr BO creation paths register here so GPU mappings follow CPU page-table invalidations. The object layer provides size and placement helpers. Command submission and VM use benefit indirectly because invalidated user memory is moved out of GPU-visible placement before CPU mappings disappear.

## Risks
The source contains an explicit FIXME: Radeon should use the full `mmu_interval_read_begin()` scheme around `get_user_pages()` to avoid unsafe PTE reads during invalidation. Invalidation may fail to reserve or validate and only logs errors while returning true. Blocking waits in invalidation require a blockable notifier range.

## Test/build signals
Build requires `CONFIG_MMU_NOTIFIER`-compatible kernel interfaces. Runtime signals include stable userptr BO behavior under `munmap`, migration, fork/exit, and memory pressure, with no "failed to reserve/wait/validate user bo" logs during stress.
