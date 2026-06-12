# Research: sources/linux/include/linux/sched/mm.h

## Purpose
Declares scheduler-facing memory-management helpers for `mm_struct` lifetime, vfork detection, allocation-context scoping, reclaim annotations, active memcg charging, mmap layout, and membarrier state.

## Important APIs/Data Structures
Key APIs include `mm_alloc()`, `mmgrab()`, `mmdrop()`, `mmdrop_sched()`, lazy TLB refcount helpers, `mmget()`, `mmget_not_zero()`, `mmput()`, `mmput_async()`, `get_task_mm()`, `mm_access()`, `exit_mm_release()`, `exec_mm_release()`, `mm_update_next_owner()`, mmap layout/unmapped-area functions, `in_vfork()`, `current_gfp_context()`, reclaim acquire/release hooks, `memalloc_retry_wait()`, `might_alloc()`, memalloc scope save/restore helpers, `set_active_memcg()`, and membarrier helpers.

## Control Flow
The header distinguishes `mm_count` lifetime pins from `mm_users` address-space pins. `mmdrop()` provides barriers required by membarrier and delegates delayed drop through RCU on PREEMPT_RT. Allocation context helpers set PF flags on `current`, then `current_gfp_context()` removes IO/FS/movable flags from GFP masks. `memalloc_retry_wait()` sets an uninterruptible state and performs short I/O-aware sleeps. Membarrier helpers check per-mm state before returning to userspace or switching mm.

## Dependencies
Includes kernel, atomic, scheduler, MM types, GFP, sync-core, and coredump headers; depends on CONFIG_PREEMPT_RT, MMU, MEMCG, LOCKDEP, FUTEX_PRIVATE_HASH, and MEMBARRIER options.

## Integration Points
Bridges scheduler task context with MM lifetime, reclaim recursion avoidance, task exit/exec, vfork, memcg charging, mmap placement, and membarrier synchronization.

## Risks
Confusing `mmgrab()` with `mmget()` can pin the wrong lifetime and allow address-space teardown. Memalloc scopes must restore exactly the saved flags or current task allocation behavior leaks. PREEMPT_RT delayed drops and membarrier barriers are ordering-sensitive.

## Test/Build Signals
Build across MMU/MEMCG/MEMBARRIER/PREEMPT_RT configs. Runtime signals include mm refcount stress, vfork/exec/exit tests, lockdep reclaim annotations, memalloc scope nesting, and membarrier selftests.
