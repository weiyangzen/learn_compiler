# Research: sources/linux/kernel/sched/ext.h

## Purpose

`ext.h` is the scheduler-core-facing declaration layer for the BPF extensible scheduler class. It lets common scheduler code call sched-ext hooks without spreading `CONFIG_SCHED_CLASS_EXT`, `CONFIG_SCHED_CORE`, `CONFIG_CGROUP_SCHED`, or `CONFIG_EXT_GROUP_SCHED` conditionals across every call site. When sched-ext is disabled, the same API names compile down to inert inline stubs with conservative defaults.

## Important APIs/Data Structures

- Lifecycle and fork hooks: `init_sched_ext_class()`, `init_scx_entity()`, `scx_pre_fork()`, `scx_fork()`, `scx_post_fork()`, and `scx_cancel_fork()`.
- Runqueue hooks: `scx_tick()`, `scx_can_stop_tick()`, `scx_rq_activate()`, `scx_rq_deactivate()`, and `scx_update_idle()`.
- Policy and task classification helpers: `scx_check_setscheduler()`, `task_should_scx()`, `task_on_scx()`, and `scx_allow_ttwu_queue()`.
- CPU performance helper: `scx_cpuperf_target()`, which reads `cpu_rq(cpu)->scx.cpuperf_target` only when sched-ext is enabled.
- Core scheduling hook under `CONFIG_SCHED_CORE`: `scx_prio_less()`.
- Cgroup scheduling hooks under `CONFIG_CGROUP_SCHED` and `CONFIG_EXT_GROUP_SCHED`: task-group init/online/offline, cgroup attach/move/cancel, weight, idle, and bandwidth setters.

The file uses scheduler data types declared elsewhere, including `struct rq`, `struct task_struct`, `struct kernel_clone_args`, `struct sched_ext_entity`, `struct task_group`, and `struct cgroup_taskset`.

## Control Flow

The header is organized as compile-time dispatch. Under `CONFIG_SCHED_CLASS_EXT`, it exposes real sched-ext entry points that scheduler core code can call. Without that configuration, it supplies static inline no-ops or simple defaults: fork succeeds, tick/activation/deactivation do nothing, `task_on_scx()` is false, queued wakeup is allowed, and the scheduler tick may stop.

Idle-state propagation has a second guard. With sched-ext enabled, `scx_update_idle()` first checks `scx_enabled()` and then calls `__scx_update_idle(rq, idle, do_notify)`. Without sched-ext, idle updates are ignored. This avoids invoking sched-ext idle bookkeeping when no extensible scheduler is active even if the kernel was built with support.

For cgroups, the API exists only when `CONFIG_CGROUP_SCHED` is in scope. If `CONFIG_EXT_GROUP_SCHED` is absent, all group methods become no-ops or success returns, preserving scheduler-core call paths without requiring cgroup sched-ext functionality.

## Dependencies

This header depends on scheduler internals providing `scx_enabled()`, `cpu_rq()`, `ext_sched_class`, and the runqueue/task/cgroup structures referenced by prototypes. Its behavior is primarily controlled by kernel configuration macros. `task_on_scx()` depends on both global sched-ext enablement and the task's `sched_class` pointer matching `ext_sched_class`.

## Integration Points

The file integrates sched-ext with fork, scheduler policy changes, periodic tick handling, runqueue activation, idle transitions, CPU performance target queries, core scheduling priority comparisons, wakeup queue policy, and cgroup scheduler operations. It is intentionally suitable for inclusion from generic scheduler code: callers can use a single API and rely on compile-time stubs when sched-ext support is not built.

## Risks

Stub return values encode policy assumptions. For example, `scx_can_stop_tick()` returns true and `scx_allow_ttwu_queue()` returns true when sched-ext is disabled; callers must treat those as disabled-mode defaults rather than active scheduler decisions. `task_on_scx()` is guarded by `scx_enabled()`, so task class checks outside active sched-ext mode return false even if a stale class pointer existed. Cgroup stubs silently accept operations, which is correct for disabled group support but can hide missing feature coverage if call sites expect active sched-ext cgroup behavior.

## Test/Build Signals

Build coverage should include sched-ext enabled and disabled configurations, cgroup scheduling with and without `CONFIG_EXT_GROUP_SCHED`, and `CONFIG_SCHED_CORE` coverage for `scx_prio_less()`. Runtime signals come from scheduler paths that call fork hooks, scheduler policy validation, idle updates, queued wakeup allowance, and cgroup attach/move/attribute changes. Disabled configurations should compile without unresolved sched-ext symbols and should preserve the documented no-op/default behavior.
