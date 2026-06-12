# Research: sources/linux/kernel/exit.c

## Purpose
This file implements task and process termination, zombie reaping, parent notification, child reparenting, process-group orphan handling, wait-family syscalls, and kernel oops termination fallback. It is the core lifecycle path from `do_exit()` through final `release_task()` and from parent `wait*()` calls through zombie collection.

## Important APIs and Data Structures
Key externally visible APIs include `do_exit()`, `make_task_dead()`, `do_group_exit()`, `kernel_waitid_prepare()`, `__do_wait()`, `kernel_wait4()`, `kernel_wait()`, `release_task()`, `put_task_struct_rcu_user()`, `rcuwait_wake_up()`, `__wake_up_parent()`, and wait syscalls. Important local structures are `struct release_task_post`, which stores pids to free after dropping `tasklist_lock`, `struct wait_opts` from `exit.h`, and `struct waitid_info` from `exit.h`.

## Control Flow
`do_exit()` marks a task exiting, synchronizes group exit and coredump state, records accounting, stops perf/unwind users of `mm`, releases memory, files, filesystem, namespaces, semaphores, shared memory, ptrace breakpoints, cgroups, task work, and other per-task resources, then calls `exit_notify()` and finally `do_task_dead()`. `exit_notify()` reparents children, handles process-group orphan signals, sets zombie/dead state, wakes or notifies parents, and releases autoreaped tasks. `release_task()` removes a dead task from pid and thread lists, flushes proc/pidfs state, releases arch thread state, signal queues, credentials/namespaces, and finally drops the RCU user reference.

## Dependencies
The file depends on most task-lifecycle subsystems: scheduler, signals, ptrace, pid namespaces, procfs/pidfs, cgroups, perf, memory management, futexes, audit, accounting, taskstats, timers, tty, io_uring, namespaces, filesystems, RCU, lockdep, sysctl, sysfs, compat syscalls, and architecture `exit_thread()`/`release_thread()` hooks.

## Integration Points
Syscall entry points include `exit`, `exit_group`, `wait4`, `waitid`, optional `waitpid`, and compat wait variants. Parent wakeups integrate with `signal->wait_chldexit` via `child_wait_callback()` and `__wake_up_parent()`. Kernel code can use `kernel_wait()` and `kernel_wait4()`. The file also exports `do_exit()` and `abort()` and exposes oops counters through sysctl/sysfs when configured.

## Risks
Ordering is critical: perf and unwind users must stop before `exit_mm()`, parent notification must happen after accounting needed by waiters is stable, and pid freeing is deferred until after locks are dropped. Wait paths drop `tasklist_lock` after selecting a child, so they use task references and `cmpxchg()` on `exit_state` to avoid double reaping. Recursive oops handling deliberately limits repeated faults with `oops_limit`. The source snapshot contains duplicate lines in `release_task()` and `find_child_reaper()`, which are maintenance/build-review signals even where behavior is unaffected.

## Test and Build Signals
Build coverage spans many configuration branches, including sysctl, sysfs, memcg, debug stack usage, futex, compat, and waitpid compatibility. Runtime signals include correct exit status encoding, single reaping of zombies, correct `WNOWAIT`, `WNOHANG`, stopped, continued, ptrace, clone, and pidfd wait behavior, proper child reparenting to subreapers or namespace init, and no leaked task references after `release_task()`.
