# Research: sources/linux/mm/mmap_lock.c

## Purpose

`mmap_lock.c` provides support code around `mm_struct::mmap_lock`, including tracepoint wrappers, per-VMA read/write locking under `CONFIG_PER_VMA_LOCK`, and careful fault-time helpers that find VMAs without deadlocking on kernel faults. It exists to let memory-management paths coordinate VMA lookup, modification, stack expansion, and tracing without embedding this logic in every fault or mmap caller.

## Important APIs/Data Structures

- Trace exports: `__mmap_lock_do_trace_start_locking()`, `__mmap_lock_do_trace_acquire_returned()`, and `__mmap_lock_do_trace_released()`.
- Per-VMA write helpers: `__vma_start_write()` and `__vma_exclude_readers_for_detach()`.
- Per-VMA read lookup helpers: `lock_vma_under_rcu()` and `lock_next_vma()`.
- Fault helper: `lock_mm_and_find_vma()`, with a no-MMU fallback.
- Internal state: `struct vma_exclude_readers_state`, `vm_area_struct::vm_refcnt`, `vm_area_struct::vm_lock_seq`, and `mm_struct::mm_lock_seq`.
- Synchronization primitives include RCU, `rcuwait`, mmap read/write locks, per-VMA lockdep helpers, and exception-table checks for kernel faults.

## Control Flow

With tracing enabled, the exported trace helpers simply forward mmap-lock events to `trace_mmap_lock_*` tracepoints. These helpers are isolated here to avoid a header dependency cycle between `linux/mmap_lock.h` and the trace event definitions.

The per-VMA write path starts with `__vma_start_write()`. It records the current mm lock sequence, calls `__vma_start_exclude_readers()` to set the `VM_REFCNT_EXCLUDE_READERS_FLAG`, waits until existing readers drain, then writes `vma->vm_lock_seq` so later read attempts can detect the write-side exclusion. `__vma_exclude_readers_for_detach()` uses the same exclusion mechanism in detaching mode and expects the VMA to become inaccessible to new readers.

The RCU read path starts in `lock_vma_under_rcu()`. It walks the maple tree under RCU, calls `vma_start_read()`, validates that the VMA still belongs to the requested `mm`, checks the sequence number, drops RCU after a stable per-VMA reference is obtained, and finally verifies that the address still lies inside the VMA. If the VMA was detached during lookup, it retries from the original address.

`lock_next_vma()` advances a VMA iterator with per-VMA read locking. When RCU lookup cannot be used or fails, it falls back to taking `mmap_read_lock_killable()`, finding the next VMA under the global mmap lock, and then taking a per-VMA read reference before releasing the global lock.

`lock_mm_and_find_vma()` is used by fault handlers. It takes `mmap_read_lock()` carefully, refusing kernel faults that are not covered by exception tables. If the address misses but the next VMA grows downward, it drops or upgrades to the mmap write lock, expands the stack with `expand_stack_locked()`, downgrades back to read mode, and returns the covering VMA.

## Dependencies

This file depends on `linux/mm.h`, `linux/mmap_lock.h`, RCU, percpu/local locks, memcg/cgroup headers, lockdep integration, trace events, and exception-table helpers under `CONFIG_LOCK_MM_AND_FIND_VMA`. It also relies on maple-tree VMA iteration APIs, `vma_refcount_put()`, `vma_start_read_locked()`, stack expansion helpers, and architecture fault context through `struct pt_regs`.

## Integration Points

The code is on the hot path for page faults, stack expansion, VMA modifications, VMA detachment, and mmap-lock observability. `mmap.c`, `mprotect.c`, `mremap.c`, munmap internals, and page-fault handlers depend on these helpers to coordinate per-VMA readers with write-side VMA mutation. The tracepoint exports integrate with kernel tracing tools that observe mmap-lock contention and acquisition outcomes.

## Risks

- The per-VMA read path deliberately allows false locked results but must never return a false unlocked result; sequence and refcount ordering are critical.
- `vma_start_read()` releases RCU on error, so callers must not unconditionally unlock RCU after an error path.
- VMA detach and reuse can race with lockless lookup; the code handles this through refcount limits, mm identity checks, and retry on `-EAGAIN`.
- Fault-side lock acquisition must avoid deadlocking on unexpected kernel faults, which is why exception-table checks are part of the locking path.
- Stack expansion temporarily changes lock mode from read to write and back; callers must honor the returned lock state.

## Test/Build Signals

Important build configurations include `CONFIG_TRACING`, `CONFIG_MMU`, `CONFIG_PER_VMA_LOCK`, `CONFIG_LOCK_MM_AND_FIND_VMA`, and no-MMU builds. Runtime signals include successful page faults through RCU VMA locking, stack-growth faults, VMA detach during munmap/mremap, mmap-lock trace events, absence of lockdep warnings, and correct fallback to global `mmap_lock` when per-VMA locking cannot prove stability.
