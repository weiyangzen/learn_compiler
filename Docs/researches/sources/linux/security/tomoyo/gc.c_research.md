# Research: sources/linux/security/tomoyo/gc.c

## Purpose
`gc.c` implements TOMOYO's deferred garbage collection for deleted policy entries, shared names, conditions, groups, domains, and securityfs I/O buffers. It coordinates `tomoyo_policy_lock`, SRCU grace periods, open securityfs cursors, refcounts, and task references so policy memory is not freed while readers can still reach it.

## Important APIs and Data Structures
- `tomoyo_memory_free()` decrements TOMOYO policy memory accounting and frees an object.
- `tomoyo_io_buffer_list` tracks open `struct tomoyo_io_buffer` objects protected by `tomoyo_io_buffer_list_lock`.
- `tomoyo_struct_used_by_io_buffer()` checks whether a policy list element is currently held by a securityfs read/write cursor.
- `tomoyo_name_used_by_io_buffer()` checks queued output strings before freeing an interned name.
- Deletion helpers release embedded references for transition controls, aggregators, managers, ACLs, domains, conditions, groups, and group members.
- `tomoyo_try_to_gc()` removes an entry from its list, waits for SRCU readers, checks other users, frees or reinjects the entry.
- `tomoyo_collect_entry()` scans all domains, namespaces, ACL groups, group member lists, shared conditions, groups, and interned names for collectable entries.
- `tomoyo_notify_gc()` registers/unregisters securityfs buffers and triggers the GC thread after write-side closure.

## Control Flow
- Policy writers mark entries deleted or decrement refcounts; they do not usually free memory directly.
- On close of a TOMOYO securityfs buffer, `tomoyo_notify_gc()` either frees the buffer immediately when no users remain or starts `tomoyo_gc_thread()` if the buffer had a write buffer, implying policy may have changed.
- `tomoyo_gc_thread()` is guarded by a static mutex, calls `tomoyo_collect_entry()`, then frees dead `tomoyo_io_buffer` instances with zero users.
- `tomoyo_collect_entry()` holds `tomoyo_policy_lock`, scans known policy containers, and calls `tomoyo_try_to_gc()` on deleted or zero-refcount entries.
- `tomoyo_try_to_gc()` unlinks under the policy lock, drops the lock for `synchronize_srcu()`, checks securityfs cursors and object-specific references, then either frees the object or reinjects it into the list.

## Dependencies
- Depends on `common.h` for all TOMOYO policy structures, shared lists, memory counters, refcount helpers, and lock declarations.
- Understands every ACL type from this subset and adjacent network/task types so it can release embedded names, groups, numbers, and conditions.
- Uses kernel kthreads, spinlocks, mutexes, SRCU, list APIs, slab accounting, and `context_unsafe()` cleanup blocks.

## Integration Points
- `common.c` registers and unregisters `struct tomoyo_io_buffer` objects with `tomoyo_notify_gc()`.
- Domain and exception policy writers in `domain.c`, `file.c`, `group.c`, `environ.c`, and `common.c` mark policy entries deleted or adjust refcounts that this file later collects.
- `memory.c` increments TOMOYO memory counters; this file decrements them on actual free.
- `condition.c` relies on `tomoyo_del_condition()` for parse failure cleanup and duplicate replacement.

## Risks
- Reinjecting entries after failed GC depends on list pointer state and the invariant that only this exclusive GC path removes entries.
- Freeing interned names while `tomoyo_io_buffer->r.w[]` still points inside their string storage would corrupt securityfs reads; `tomoyo_name_used_by_io_buffer()` is critical.
- Domain freeing must wait for `domain->users` to reach zero because task security blobs can still point at old domains.
- ACL deletion helpers must be updated whenever a new ACL type or embedded reference is added.
- `head->w.domain` is inspected by GC; write buffers must initialize and clear this pointer consistently.

## Test and Build Signals
- Runtime tests should repeatedly add/delete policies while reading securityfs files, closing writers, and exercising active tasks in deleted domains.
- Stress tests should combine ACL groups, conditions, shared names, and open readers to verify reinjection paths and delayed freeing.
- Build/static signals include switch coverage for all ACL types and policy IDs, lockdep coverage for spinlock/mutex interactions, and no memory-accounting underflow.
