# Research: sources/linux/mm/mmu_notifier.c

## Purpose

`mmu_notifier.c` implements the subscription system that lets secondary MMU users, such as KVM or device drivers with shadow page tables, observe changes to a process address space. It supports classic hlist-based notifiers, interval-tree notifiers for virtual-address ranges, release callbacks during address-space teardown, young-bit queries, invalidation start/end sequencing, and safe registration/removal with SRCU.

## Important APIs/Data Structures

- Classic notifier lifecycle: `mmu_notifier_register()`, `__mmu_notifier_register()`, `mmu_notifier_get_locked()`, `mmu_notifier_unregister()`, `mmu_notifier_put()`, `mmu_notifier_synchronize()`, and `__mmu_notifier_subscriptions_destroy()`.
- Invalidation APIs: `__mmu_notifier_invalidate_range_start()`, `__mmu_notifier_invalidate_range_end()`, and `__mmu_notifier_arch_invalidate_secondary_tlbs()`.
- Interval notifier APIs: `mmu_interval_read_begin()`, `mmu_interval_notifier_insert()`, `mmu_interval_notifier_insert_locked()`, and `mmu_interval_notifier_remove()`.
- Other callbacks: `__mmu_notifier_release()`, `__mmu_notifier_clear_flush_young()`, `__mmu_notifier_clear_young()`, and `__mmu_notifier_test_young()`.
- Core data includes global `srcu`, `struct mmu_notifier_subscriptions`, `struct mmu_notifier`, `struct mmu_interval_notifier`, `struct mmu_notifier_range`, the hlist of subscriptions, cached interval tree, invalidation sequence, active invalidation count, waitqueue, and deferred interval update list.

## Control Flow

Classic registration requires the mmap write lock in `__mmu_notifier_register()`. If the `mm` does not yet have subscriptions, it allocates and initializes `struct mmu_notifier_subscriptions`, takes all MM locks with `mm_take_all_locks()`, publishes the subscriptions pointer with release ordering, pins the `mm` with `mmgrab()`, and inserts the notifier into the hlist under the subscriptions spinlock. `mmu_notifier_register()` wraps this in mmap write locking. `mmu_notifier_get_locked()` reuses an existing notifier with matching ops or allocates one through `ops->alloc_notifier()`.

Invalidation starts in `__mmu_notifier_invalidate_range_start()`. If interval subscribers exist, `mn_itree_invalidate()` marks a write-side invalidation window, walks overlapping interval-tree nodes, calls either `invalidate_start()` plus later `invalidate_finish()` or the single `invalidate()` callback, and returns `-EAGAIN` for non-blocking callers when a subscriber cannot proceed. Classic hlist subscribers are then called under SRCU by `mn_hlist_invalidate_range_start()`. If any non-blocking classic callback fails, already-started end callbacks are invoked immediately.

Invalidation ends in `__mmu_notifier_invalidate_range_end()`. It closes the interval-tree write window with `mn_itree_inv_end()`, which updates the sequence, applies deferred interval inserts/removes, and wakes waiters. It also calls classic `invalidate_range_end()` callbacks under SRCU.

Interval readers call `mmu_interval_read_begin()` to obtain a sequence and wait out any active invalidation that already collided. Their caller-side retry check, paired with the subscriber's user lock and `mmu_interval_set_seq()`, detects whether shadow PTEs were built across an invalidation. Insert/remove operations defer interval-tree changes if an invalidation is active so the invalidation walk remains deterministic.

Release and teardown flow through `__mmu_notifier_release()`. It sends a full-range release event to interval subscribers, calls classic `release()` callbacks under SRCU, removes hlist entries that beat unregister, and synchronizes SRCU before `exit_mmap()` frees pages. `mmu_notifier_unregister()` and `mmu_notifier_put()` remove subscriptions and arrange synchronous or async freeing.

## Dependencies

This file depends on `linux/mmu_notifier.h`, RCU hlist primitives, SRCU, interval-tree APIs, scheduler waitqueues, slab allocation, mmap locking, `mm_take_all_locks()`, and VMA helpers from `vma.h`. Callback contracts are supplied by `struct mmu_notifier_ops` and `struct mmu_interval_notifier_ops`.

## Integration Points

MM paths that unmap, remap, protect, age, or destroy mappings call into these notifier hooks before and after changing CPU page tables. Secondary MMU users consume the callbacks to drop or update shadow translations. `exit_mmap()` calls `mmu_notifier_release()` before tearing down mappings. Page aging paths use the clear/test young helpers. Architecture-specific secondary TLB invalidation can be routed through `arch_invalidate_secondary_tlbs`.

## Risks

- Non-blocking invalidations can return `-EAGAIN`; callers must obey the rule that a failed start is not followed by a normal end.
- Interval-tree updates during invalidation are deferred, so remove callers may sleep waiting for the invalidation sequence to advance.
- `mmu_notifier_put()` frees asynchronously through SRCU; modules using it must call `mmu_notifier_synchronize()` before unload.
- Callback ordering matters: release must happen before pages are freed, and unregister must wait for any concurrent release or invalidation callback.
- Classic notifiers must not register conflicting secondary-TLB and range-invalidation callback styles in the same ops.
- Sequence wrap is handled by odd/even protocol assumptions; interval subscribers must set their sequence as required by the API.

## Test/Build Signals

Build signals include `CONFIG_MMU_NOTIFIER`, lockdep, SRCU, interval notifier users, and drivers that implement classic notifier ops. Runtime signals include KVM or device secondary-MMU invalidations under munmap/mremap/mprotect, correct `-EAGAIN` behavior for non-blocking invalidations, clean module unload after `mmu_notifier_put()` plus synchronize, release callbacks before `exit_mmap()` frees pages, and no lockdep or SRCU use-after-free reports during concurrent register/unregister/remove.
