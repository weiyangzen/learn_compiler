# Research: sources/linux/kernel/fork.c

## Purpose
`fork.c` implements the common process and thread creation path for `fork(2)`, `vfork(2)`, legacy `clone(2)`, `clone3(2)`, `kernel_thread()`, `user_mode_thread()`, idle task creation, and selected `unshare(2)` helpers. It also owns allocation and teardown plumbing for `task_struct`, kernel stacks, `mm_struct`, signal/file/fs caches, pidfds during clone, vfork synchronization, and the `kernel.threads-max` sysctl.

## Important APIs/Data Structures
- Global accounting and locks include `total_forks`, `nr_threads`, `max_threads`, per-cpu `process_counts`, `tasklist_lock`, and `mmlist_lock`.
- Allocation caches include `task_struct_cachep`, `signal_cachep`, `sighand_cachep`, `files_cachep`, `fs_cachep`, and `mm_cachep`.
- Main creation APIs are `copy_process()`, `kernel_clone()`, `kernel_thread()`, `user_mode_thread()`, `fork_idle()`, `create_io_thread()`, and syscall wrappers for `fork`, `vfork`, `clone`, and `clone3`.
- Memory lifetime APIs include `mm_alloc()`, `mmput()`, `mmput_async()`, `__mmdrop()`, `set_mm_exe_file()`, `replace_mm_exe_file()`, `get_mm_exe_file()`, `get_task_exe_file()`, `get_task_mm()`, and `mm_access()`.
- Copy helpers split process context by subsystem: `dup_task_struct()`, `copy_mm()`, `copy_fs()`, `copy_files()`, `copy_sighand()`, `copy_signal()`, `copy_seccomp()`, and `copy_thread()` from architecture code.
- `kernel_clone_args` is the central internal argument carrier populated by syscall-specific wrappers and `copy_clone_args_from_user()`.

## Control Flow
The boot path calls `fork_init()`, `mm_cache_init()`, and `proc_caches_init()` to initialize slab caches, limits, task lockdep state, uprobes, and related process caches. `kernel_clone()` validates caller-visible clone combinations, selects ptrace event type, delegates construction to `copy_process()`, then installs parent TID, handles vfork completion setup, wakes the new task, emits ptrace/sched events, and waits for vfork completion when requested.

`copy_process()` performs most construction. It first rejects invalid namespace, signal, thread, pidfd, autoreap, and no-new-privilege flag combinations. It then delays group signals, duplicates the task and stack, copies credentials, enforces RLIMIT_NPROC and `threads-max`, initializes task-local state, runs scheduler/perf/audit/security setup, copies semundo/files/fs/sighand/signal/mm/namespaces/io/thread state, allocates a PID, prepares pidfd state, initializes futex task state, assigns PID and thread-group fields, runs cgroup admission, optionally allocates a default futex private hash for `CLONE_VM` siblings, then takes `tasklist_lock` to publish the task into parent, global task, PID, and thread lists. Error labels unwind in the reverse order of acquired resources.

`clone3()` copies a versioned `struct clone_args`, validates stack and flags, and then uses the same `kernel_clone()` path. `ksys_unshare()` is separate because it mutates the current live task rather than building an inactive child.

## Dependencies
This file depends on scheduler, signal, PID namespace, cgroup, credential, security, audit, perf, ptrace, memory-management, namespace, file descriptor, fs, futex, io_uring, livepatch, rseq, user-events, and architecture thread-copy APIs. It includes `../mm/internal.h` for `dup_mmap()` and trace headers for sched/task tracepoints.

## Integration Points
- Futex integration is explicit through `futex_mm_init()`, `futex_hash_free()`, `futex_init_task()`, and `futex_hash_allocate_default()`.
- VM integration occurs through `mm_init()`, `dup_mm()`, `dup_mmap()`, `exit_mmap()`, `lru_gen_add_mm()`, and `mmu_notifier_subscriptions_init()`.
- Scheduler integration surrounds creation with `sched_fork()`, `sched_cgroup_fork()`, `sched_core_fork()`, `wake_up_new_task()`, and `sched_post_fork()`.
- PID and pidfd integration occurs through `alloc_pid()`, `pidfd_prepare()`, `fd_install()`, and `attach_pid()`.
- Sysctl integration registers `kernel/threads-max` from `init_fork_sysctl()`.

## Risks
- `copy_process()` has many staged resources; missing or misordered unwind paths can leak refs, leave cgroup/scheduler state inconsistent, or publish a partially initialized task.
- Clone flag validation is security-sensitive, especially combinations involving namespaces, threads, pidfds, autoreap, no-new-privs, and cgroups.
- Task publication under `tasklist_lock` and `sighand->siglock` has tight ordering with signal delivery, ptrace, pid namespace teardown, and child reaper assignment.
- VM duplication and `mmput()` paths must pair futex hash lifetime, executable file references, module references, and MMU context teardown.
- Vfork synchronization must avoid use-after-free by taking the task reference before wakeup and releasing it after completion.

## Test/Build Signals
- Build coverage comes from architecture syscall availability macros such as `__ARCH_WANT_SYS_FORK`, clone ABI variants, `CONFIG_MMU`, `CONFIG_COMPAT`, `CONFIG_FUTEX_PRIVATE_HASH`, and many subsystem options.
- Runtime signals include successful `fork`, `vfork`, `clone`, `clone3`, `unshare`, pidfd, namespace, and cgroup tests, plus `kernel.threads-max` sysctl behavior.
- Failure-path coverage should stress RLIMIT_NPROC, pid allocation failure, pidfd copyout failure, cgroup admission failure, namespace and credential errors, and `dup_mmap()` failure.
