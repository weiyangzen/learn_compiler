# Research: sources/linux/include/linux/mmap_lock.h

## Purpose
This header defines the locking API for `mm_struct::mmap_lock` and, when enabled, per-VMA locking. It wraps rwsem operations with tracing, lockdep assertions, sequence-count handling, and VMA reference-count rules.

## Important APIs/data structures
- `MMAP_LOCK_INITIALIZER()` initializes the mmap rwsem field inside an `mm_struct`.
- `mmap_write_lock()`, `mmap_write_lock_nested()`, `mmap_write_lock_killable()`, `mmap_write_unlock()`, and `mmap_write_downgrade()` manage write-side mmap locking.
- `mmap_read_lock()`, `mmap_read_lock_killable()`, `mmap_read_trylock()`, `mmap_read_unlock()`, and `mmap_read_unlock_non_owner()` manage read-side locking.
- `mmap_assert_locked()` and `mmap_assert_write_locked()` express locking preconditions.
- With `CONFIG_PER_VMA_LOCK`, helpers such as `vma_lock_init()`, `vma_start_write()`, `vma_start_write_killable()`, `vma_end_read()`, `vma_mark_attached()`, `vma_mark_detached()`, `lock_vma_under_rcu()`, and `lock_next_vma()` coordinate VMA locks and RCU lookup.
- Trace hooks cover start-locking, acquire-returned, and released events.

## Control flow
Write locking starts tracing, takes the rwsem, begins the mmap sequence count, then reports success. Write unlock reports release, ends all VMA write locks via the sequence count, and releases the rwsem. Read locking takes the read side and reports through tracing. Per-VMA locking uses `vm_refcnt`, `vm_lock_seq`, and `mm_lock_seq` to block readers while a writer modifies or detaches a VMA, waking waiters when the last reader leaves.

## Dependencies
The header depends on lockdep, MM types, VM debug macros, rwsems, tracepoint definitions, cleanup guards, and scheduler MM helpers. It forward-declares `rcuwait_wake_up()` to avoid a dependency loop.

## Integration points
All VMA tree walking, fault handling, mmap/munmap/mremap, and VMA mutation code uses this API. Per-VMA locking integrates with `vm_area_struct` fields from `mm_types.h`, RCU VMA lookup, lockdep, `rcuwait`, and maple-tree iterators. Tracing integrates with mmap lock contention analysis.

## Risks
The per-VMA refcount state machine is subtle: incorrect increments, detach handling, or sequence count updates can permit use-after-free, missed writer exclusion, or deadlock. Calling `vma_end_write_all()` manually can release more VMA write locks than intended. Missing trace or sequence operations around raw rwsem use would break observability and per-VMA lock correctness.

## Test/build signals
Build with and without `CONFIG_PER_VMA_LOCK`, `CONFIG_TRACING`, `CONFIG_LOCKDEP`, and `CONFIG_DEBUG_LOCK_ALLOC`. Runtime signals include lockdep coverage, mmap lock tracepoints, concurrent page faults during VMA mutation, RCU VMA lookup, killable lock acquisition, and stress from `mmap`, `munmap`, `mremap`, and multithreaded fault workloads.
