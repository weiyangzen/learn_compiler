# Research: sources/linux/include/linux/mmu_notifier.h

## Purpose
This header defines the MMU notifier API used by secondary MMUs and device mappings to track changes in a process address space. It covers subscription lifetime, invalidation events, interval notifiers, young-bit queries, secondary TLB invalidation, and no-op stubs when notifier support is disabled.

## Important APIs/data structures
- `enum mmu_notifier_event` describes invalidation reasons such as unmap, clear, protection changes, soft-dirty, release, migrate, and device-exclusive conversion.
- `struct mmu_notifier_ops` defines release, young-bit, range invalidation start/end, secondary TLB invalidation, and get/put lifetime callbacks.
- `struct mmu_notifier` stores list linkage, ops, subscribed mm, RCU head, and user count.
- `struct mmu_interval_notifier`, `struct mmu_interval_notifier_ops`, and `struct mmu_interval_notifier_finish` support interval-based invalidation with optional two-pass start/finish callbacks.
- `struct mmu_notifier_range` carries mm, start/end, flags, event, and optional owner.
- Public APIs include registration/get/put/unregister, interval insert/remove/read-begin/read-retry, notifier release, young-bit helpers, invalidate range start/end, secondary TLB invalidation, subscription init/destroy, and range initialization.

## Control flow
Subscribers register against an `mm_struct`. Before the core VM changes mappings in a range, it initializes `mmu_notifier_range` and calls invalidate start, optionally nonblocking. After page-table changes and frees, it calls invalidate end. Secondary MMUs must stop installing translations in the range during the start/end window and drop or flush existing translations according to callback rules. Interval notifier readers use a sequence value from `mmu_interval_read_begin()` and retry if invalidation changed the sequence.

## Dependencies
The header depends on list and spinlock support, `mm_types.h`, `mmap_lock.h`, SRCU, and interval trees. It relies on `CONFIG_MMU_NOTIFIER` to select real APIs versus stubs.

## Integration points
`mm_struct::notifier_subscriptions` from `mm_types.h` stores notifier state. KVM, GPU, RDMA, HMM, device-private memory, and architecture secondary TLB users are typical subscribers. Range invalidation integrates with rmap locks, mmap locking, migration, mprotect, munmap, release, and TLB shootdown paths.

## Risks
Callback context rules are strict: nonblock invalidation must return `-EAGAIN` if sleeping is required, and notifiers that can fail start cannot implement end. Missing range invalidation can leave stale device translations to freed or reused pages. Owner filtering for migration/exclusive events must be correct. Interval notifier sequence handling requires caller-provided locking around read-retry pairing.

## Test/build signals
Build with and without `CONFIG_MMU_NOTIFIER`, plus lockdep where available. Runtime coverage should include KVM or device secondary MMU mappings, munmap/mremap/mprotect, page migration, device-private/exclusive conversions, process exit, nonblocking OOM invalidation, young-bit aging, interval notifier retry loops, and notifier unregister/synchronize paths.
