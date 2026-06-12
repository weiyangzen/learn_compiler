# Research: sources/linux/kernel/sched/syscalls.c

## Purpose
`syscalls.c` implements user-facing and kernel-facing scheduler policy, priority, affinity, yield, and round-robin interval operations. It translates syscall ABI structures into scheduler-internal `sched_attr` changes, performs permission and resource-limit checks, applies scheduler class changes safely under task/runqueue locks, and exposes helper APIs for kernel code to set FIFO or normal scheduling.

## Important APIs/Data Structures
Priority helpers include `__normal_prio()`, `normal_prio()`, `effective_prio()`, `set_user_nice()`, `can_nice()`, and `task_prio()`. Task lookup helpers include `find_process_by_pid()`, `find_get_task()`, and a cleanup class for task references. Scheduler parameter mutation is centered on `__sched_setscheduler()`, `_sched_setscheduler()`, `sched_setscheduler()`, `sched_setattr()`, `sched_setattr_nocheck()`, `sched_setscheduler_nocheck()`, `sched_set_fifo()`, `sched_set_fifo_low()`, `sched_set_fifo_secondary()`, and `sched_set_normal()`.

Syscall entry points include `nice`, `sched_setscheduler`, `sched_setparam`, `sched_setattr`, `sched_getscheduler`, `sched_getparam`, `sched_getattr`, `sched_setaffinity`, `sched_getaffinity`, `sched_yield`, `sched_get_priority_max`, `sched_get_priority_min`, `sched_rr_get_interval`, and the compat time32 interval variant. Affinity APIs include `dl_task_check_affinity()`, `__sched_setaffinity()`, `sched_setaffinity()`, `sched_getaffinity()`, and `get_user_cpu_mask()`. Yield APIs include `do_sched_yield()`, exported `yield()`, and `yield_to()`.

The file works with `struct task_struct`, `struct sched_attr`, `struct sched_param`, `struct affinity_context`, `struct rq`, `struct rq_flags`, `struct cpumask`, `struct sched_change_ctx`, and per-task fields such as policy, priority, nice value, reset-on-fork, utilization clamps, CPU masks, and deadline parameters.

## Control Flow
Nice changes validate bounds and privilege, lock the target task's runqueue, and either update only `static_prio` for RT/deadline tasks or use `sched_change` to dequeue, update weight/priority, and requeue normal tasks. User scheduler changes flow through syscall copy helpers into `__sched_setscheduler()`, which validates policy, flags, priorities, deadline parameters, uclamp values, permissions, LSM hooks, cpuset stability, RT group constraints, deadline bandwidth, and sched_ext acceptance before changing state.

`__sched_setscheduler()` locks the task runqueue, rejects stop tasks, rechecks racing policy changes, computes the new effective priority and next scheduler class, then uses `sched_change` to safely dequeue the task, update parameters/class/priority/uclamp, and requeue with correct enqueue flags. It then releases locks, optionally adjusts PI state, and runs balance callbacks.

Affinity changes copy a user mask, check ownership/capability and LSM policy, intersect with cpuset-allowed CPUs, validate deadline admission constraints, call `__set_cpus_allowed_ptr()`, and retry against a refreshed cpuset mask if a concurrent cpuset update raced. Getter syscalls read policy, RT priority, `sched_attr`, or active CPU masks under RCU and relevant locks before copying results to user space.

Yield flow locks the current runqueue, updates yield stats, delegates to the current class `yield_task()` callback, releases the rq lock without immediate preemption, and calls `schedule()`. `yield_to()` locks the target task and both runqueues, checks class compatibility and runnable state, delegates to `yield_to_task()`, and may reschedule the target CPU.

## Dependencies
The file includes public scheduler, cpuset, debug, and UAPI sched type headers plus private `sched.h` and `autogroup.h`. It depends on scheduler class callbacks, deadline parameter helpers, fair parameter helpers, uclamp helpers, cpuset locking and masks, security hooks, capability checks, resource limits, RCU task lookup, copy-to/from-user helpers, PI/RT mutex helpers when enabled, and runqueue locking from `sched.h`.

## Integration Points
This file is the main integration point between user-space scheduler syscalls and scheduler internals. It also exposes kernel APIs used by other subsystems to set FIFO or normal task policy without user permission checks. Affinity operations integrate scheduler masks with cpusets and deadline root-domain admission. Yield operations integrate syscall behavior with class-specific queue manipulation. Getter syscalls provide ABI-compatible views of internal policy, priority, runtime slice, deadline, and uclamp state.

## Risks
Policy changes are race-prone because target tasks may be running, migrating, PI-boosted, changing cpusets, or changing policy concurrently. The recheck path in `__sched_setscheduler()` is essential; removing it can apply stale policy assumptions. Deadline admission depends on root-domain span and bandwidth, so affinity or cpuset races can violate admission guarantees if not handled. Uclamp validation must occur before enabling static keys and before locked mutation. ABI handling in `sched_copy_attr()` must preserve forward/backward compatibility and report the kernel structure size on `-E2BIG`.

Permission checks are subtle: unprivileged users may lower some priorities, but RT, deadline, ownership, reset-on-fork, and idle-policy transitions have special rules. Yield semantics must not be treated as a progress guarantee. Kernel nocheck helpers bypass user permission checks and must be used only by trusted internal callers.

## Test/Build Signals
Build coverage should include syscall, compat time32, `__ARCH_WANT_SYS_NICE`, `CONFIG_UCLAMP_TASK`, `CONFIG_RT_MUTEXES`, `CONFIG_RT_GROUP_SCHED`, `CONFIG_SCHED_CLASS_EXT`, `CONFIG_SMP`, and deadline configurations. Runtime signals include exercising `nice`, `sched_setscheduler`, `sched_setattr`, `sched_getattr`, affinity get/set, yield, `yield_to`, RR interval queries, cpuset changes racing with affinity, RT rlimit enforcement, deadline bandwidth failures, uclamp min/max validation, LSM denial paths, and PI-boosted policy changes.
