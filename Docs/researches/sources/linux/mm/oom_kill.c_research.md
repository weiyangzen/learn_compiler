# Research: sources/linux/mm/oom_kill.c

## Purpose

`sources/linux/mm/oom_kill.c` implements the kernel out-of-memory killer. It determines whether an allocation failure is global, cpuset-limited, mempolicy-limited, or memcg-limited; selects a victim; emits diagnostics; optionally panics; marks victims for memory reserves; sends kill signals; and, on MMU builds, runs the OOM reaper to reclaim anonymous memory before process exit fully completes.

## Important APIs and Data Structures

- `DEFINE_MUTEX(oom_lock)`: serializes OOM killer invocations and disable operations.
- `DEFINE_MUTEX(oom_adj_mutex)`: serializes oom score adjustment updates.
- `struct oom_control`: caller-provided OOM context used throughout selection and killing.
- `oom_badness(struct task_struct *p, unsigned long totalpages)`: calculates candidate score from RSS, swap, page tables, and `oom_score_adj`.
- `out_of_memory(struct oom_control *oc)`: top-level OOM killer entry point.
- `mark_oom_victim()`, `exit_oom_victim()`: manage `TIF_MEMDIE`, `oom_victims`, and victim lifetime accounting.
- `oom_killer_disable()` / `oom_killer_enable()`: suspend OOM killing while waiting for existing victims to exit.
- OOM reaper state under `CONFIG_MMU`: `oom_reaper_th`, `oom_reaper_list`, `oom_reaper_lock`, and `oom_reaper_wait`.
- `process_mrelease(pidfd, flags)`: syscall to reap memory of a dying process through pidfd.
- `register_oom_notifier()` and `unregister_oom_notifier()`: global OOM notification chain.

## Control Flow

`out_of_memory()` first rejects work while the OOM killer is disabled. For global OOM, it runs notifier callbacks and returns if memory was freed. If `current` is already exiting and likely to free memory, it is marked as a victim and queued for reaping. Non-filesystem global allocation contexts avoid killing. The function then classifies constraints with `constrained_alloc()`, applies `panic_on_oom`, optionally kills the allocating task when configured, or scans tasks with `select_bad_process()`.

Selection uses `oom_evaluate_task()` over either memcg tasks or all processes. It filters unkillable tasks, cpuset or mempolicy-ineligible tasks, tasks sharing already-doomed memory unless `MMF_OOM_SKIP` is set, and explicitly protected tasks. It gives `oom_task_origin()` the maximum score and otherwise compares `oom_badness()` results.

`oom_kill_process()` handles a chosen victim. If the victim is already exiting and all users of its mm are dying, it only marks and queues it. Otherwise it rate-limits diagnostics, prints headers and eligible task tables, resolves memory cgroup group-kill policy, and calls `__oom_kill_process()`. That function finds a thread with an mm, sends `SIGKILL`, marks the victim, logs memory usage, kills other user processes sharing the same mm, and queues the reaper unless init pins the mm.

The OOM reaper waits on `oom_reaper_wait`, removes queued victims, tries to take `mmap_read_trylock()`, skips un-reapable or already skipped mm's, zaps anonymous and private VMAs in reverse order, retries briefly on failure, marks `MMF_OOM_SKIP`, and drops its task reference. `process_mrelease()` exposes the same low-level reaping primitive for a dying pidfd target under normal syscall validation.

## Dependencies

This file depends on scheduler task iteration and locking, memcg APIs, cpuset and mempolicy checks, signal delivery, mm flags, vma traversal, TLB/zap helpers, notifier chains, sysctl registration, tracing, ratelimiting, kthreads, timers, and pidfd lookup. NUMA-specific eligibility is conditionally compiled under `CONFIG_NUMA`; the reaper and `process_mrelease()` implementation depend on `CONFIG_MMU`.

## Integration Points

The page allocator calls `out_of_memory()` after serious allocation failure. Page fault handling calls `pagefault_out_of_memory()` when a memcg OOM may need synchronization. Memcg code provides task scans, group-kill selection, and protected memory diagnostics. Sysctl integration exposes `vm.panic_on_oom`, `vm.oom_kill_allocating_task`, and `vm.oom_dump_tasks`. Process exit calls `exit_oom_victim()` to release victim accounting. User space can invoke `process_mrelease()` through pidfd to reclaim a dying process's memory.

## Risks

Victim selection trades precision for robustness. Races with exiting tasks are handled by `find_lock_task_mm()`, but stale mm state, vfork, coredump, and shared-mm users can still affect kill usefulness. OOM reaping intentionally skips hugetlb and PFNMAP VMAs and may set `MMF_UNSTABLE`, affecting user-copy stability. Incorrect constraint detection can kill a task outside the failing domain or panic unexpectedly with `panic_on_oom`. Reaper timing is delicate: running too early can disturb exit paths; running too late prolongs OOM stalls. The code is heavily concurrent and relies on task locks, RCU, mm locks, atomic counters, and timer references being balanced.

## Test and Build Signals

Runtime signals include `oom-kill:` summaries, task tables, reaper logs, `OOM killer enabled/disabled`, `Out of memory and no killable processes`, and tracepoints from `trace/events/oom.h`. Coverage should include global OOM, memcg OOM with and without group kill, cpuset and mempolicy constrained OOM, sysrq OOM, `panic_on_oom` modes, `oom_kill_allocating_task`, OOM reaper success and retry paths, and `process_mrelease()` return cases. Build coverage should include `CONFIG_MMU`, !`CONFIG_MMU`, `CONFIG_NUMA`, and sysctl-enabled configurations.
