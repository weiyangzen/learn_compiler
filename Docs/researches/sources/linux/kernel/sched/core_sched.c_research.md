# Research: sources/linux/kernel/sched/core_sched.c

## Purpose
`core_sched.c` implements the userspace-facing core scheduling cookie operations and force-idle accounting helpers for SMT core scheduling. It lets tasks create, share, clone, and release opaque cookies used by the scheduler to decide which tasks may run together on sibling CPUs.

## Important APIs/Data Structures
- `struct sched_core_cookie` wraps a `refcount_t`; the allocated object's address is the task cookie value.
- `sched_core_alloc_cookie()`, `sched_core_get_cookie()`, and `sched_core_put_cookie()` manage cookie lifetime and call `sched_core_get()`/`sched_core_put()` when the first/last cookie reference exists.
- `sched_core_update_cookie()` swaps `task_struct::core_cookie` under the task rq lock, maintaining core runqueue membership.
- `sched_core_fork()` and `sched_core_free()` clone and release cookies across task lifetime events.
- `sched_core_share_pid()` implements `PR_SCHED_CORE` commands for get, create, share-to, and share-from operations.
- With `CONFIG_SCHEDSTATS`, `__sched_core_account_forceidle()` and `__sched_core_tick()` charge forced-idle time to runnable tasks.

## Control Flow
The `prctl(PR_SCHED_CORE, ...)` path enters `sched_core_share_pid()`, validates SMT availability, pid type, command, and user pointer rules, then obtains and permission-checks the target task with `ptrace_may_access()`. `GET` clones the task cookie and returns a hashed identifier to userspace. `CREATE` allocates a new cookie. `SHARE_TO` clones the caller's cookie and applies it to a target thread, thread group, or process group after checking each affected task. `SHARE_FROM` clones a target thread's cookie and applies it to the caller. Cookie replacement dequeues a core-scheduled task if necessary, swaps the pointer, re-enqueues it if still queued, and reschedules a currently running task whose compatibility may have changed.

For schedstats, a core tick observes `rq->core_forceidle_*` state, computes elapsed forced-idle time, scales it for multiple SMT siblings or multiple occupied siblings, and charges the amount through `__account_forceidle_time()`.

## Dependencies
This file depends on scheduler internals from `sched.h`, runqueue locking, core scheduling helpers, task list iteration, RCU pid lookup, refcounting, `ptrace_may_access()`, user access helpers, SMT static key state, and optional scheduler statistics support.

## Integration Points
- `sched_core_fork()` and `sched_core_free()` integrate with task fork/free paths.
- `sched_core_share_pid()` is called by the `PR_SCHED_CORE` prctl implementation.
- Cookie updates interact with core scheduling enqueue/dequeue state through `sched_core_enqueued()`, `sched_core_enqueue()`, and `sched_core_dequeue()`.
- Force-idle accounting feeds `task_struct::stats.core_forceidle_sum` and cputime `CPUTIME_FORCEIDLE` through `cputime.c`.

## Risks
Cookie lifetime is tied to both task references and global core scheduling enablement; missing a get/put can leak core-scheduling state or free a cookie still referenced by a task. Group operations walk task lists under `tasklist_lock`, so permission failures must stop before partially applying unauthorized changes. Updating a cookie on a running task can invalidate sibling compatibility and must trigger rescheduling. Force-idle accounting assumes recently updated core rq clocks and valid `core_forceidle_count`/occupation state.

## Test/Build Signals
Build coverage should include `CONFIG_SCHED_CORE` with and without `CONFIG_SCHEDSTATS`. Runtime signals include successful `PR_SCHED_CORE_GET/CREATE/SHARE_TO/SHARE_FROM` behavior, expected `-ENODEV`, `-EINVAL`, `-ESRCH`, `-EPERM`, and `-ENOMEM` failures, cookie inheritance across fork, cookie release at task exit, and nonzero forced-idle stats when incompatible cookies force SMT sibling idling.
