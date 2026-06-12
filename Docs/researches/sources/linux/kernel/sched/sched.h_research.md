# Research: sources/linux/kernel/sched/sched.h

## Purpose
`sched.h` is the private scheduler core header. It collects the scheduler's internal data structures, policy helpers, runqueue locking primitives, scheduling-class interface, topology accessors, accounting hooks, capacity/utilization helpers, and feature-gated stubs used by scheduler implementation files. It is the shared contract that lets the individual fair, RT, deadline, stop, idle, topology, stats, syscall, and optional sched_ext components manipulate common scheduler state consistently.

## Important APIs/Data Structures
The header defines policy helpers such as `idle_policy()`, `normal_policy()`, `fair_policy()`, `rt_policy()`, `dl_policy()`, `valid_policy()`, and per-task policy tests. It provides conversion and scaling helpers including `scale_load()`, `scale_load_down()`, `cap_scale()`, `NS_TO_JIFFIES()`, cgroup weight conversions, deadline bandwidth constants, utilization clamp helpers, and CPU utilization helpers.

Major data structures include `struct rq`, the per-CPU runqueue containing class runqueues, clocks, current/donor task pointers, root-domain and sched-domain links, load averages, stop task, active-balance state, nohz state, hrtick state, scheduler statistics, and feature-specific state. Class-specific state is represented by `struct cfs_rq`, `struct rt_rq`, `struct dl_rq`, `struct rt_prio_array`, `struct rt_bandwidth`, `struct dl_bw`, and optional sched_ext `struct scx_rq`. Topology and load-balancing state is represented by `struct root_domain`, `struct perf_domain`, `struct sched_group`, `struct sched_group_capacity`, and per-CPU sched-domain pointers.

The central dispatch interface is `struct sched_class`, with callbacks for enqueue/dequeue, yield, wakeup preemption, balancing, picking tasks, task switch transitions, CPU selection, migration, rq online/offline, tick handling, priority changes, reweighting, RR interval reporting, current-task accounting, and optional group/core hooks. `DEFINE_SCHED_CLASS()` places class instances into linker-ordered sections, and helpers such as `for_each_active_class()` iterate the active class list.

## Control Flow
Scheduler code enters this header through inline guards and helpers rather than by executing a single top-level function. Task state changes normally acquire `task_rq_lock()` or `rq_lock*()`, update the runqueue clock, use `sched_change_begin()`/`sched_change_end()` or direct enqueue/dequeue helpers, and then call class callbacks through `p->sched_class` or `rq->donor->sched_class`. Runqueue clock helpers enforce lock ownership and update discipline through `rq_pin_lock()`, `rq_unpin_lock()`, `rq_clock()`, `rq_clock_task()`, and `RQCF_*` flags.

Multi-runqueue operations use ordered locking through `double_rq_lock()`, `double_lock_balance()`, `double_rq_unlock()`, and address or core-aware ordering from `rq_order_less()`. The `add_nr_running()` and `sub_nr_running()` helpers update hot counters, overloaded root-domain state, tracepoints, and tick dependencies. CPU migration and affinity paths rely on `set_task_rq()`, `__set_task_cpu()`, `task_allowed_on_cpu()`, and `move_queued_task_locked()`.

Scheduling-domain consumers use `for_each_domain()`, `highest_flag_domain()`, `lowest_flag_domain()`, and per-CPU cached domain pointers. Optional subsystems are compiled behind static keys or stubs so common call sites can remain unconditional for schedstats, PSI, NUMA, core scheduling, hrtick, uclamp, IRQ-time accounting, cpufreq, EAS, membarrier, and MM CID handling.

## Dependencies
This header depends on a broad set of kernel scheduler, locking, cgroup, cpumask, time, RCU, tracing, proc, sysctl, cpufreq, topology, PSI, wait, workqueue, and architecture headers. It includes local scheduler headers `cpupri.h`, `cpudeadline.h`, `stats.h`, and `ext.h`, and it references local generated or companion inputs such as `features.h` and `<linux/sched/sd_flags.h>`.

Many declarations depend on definitions outside this file, including scheduler class implementations, core runqueue code, load balancing, fair/RT/deadline logic, topology rebuild code, syscall policy changes, schedstats, sched_ext, and architecture hooks such as `arch_scale_cpu_capacity()`, `arch_asym_cpu_priority()`, and optional frequency-invariance helpers.

## Integration Points
`sched.h` is included by scheduler implementation files that need private access to `struct rq`, class runqueues, root domains, and scheduler locks. It integrates user-visible policy operations through exported declarations such as `__sched_setscheduler()` and `__sched_setaffinity()`, topology code through root-domain and sched-domain declarations, statistics code through `stats.h`, simple wait queues through `try_to_wake_up()` and swait declarations, cpufreq through `cpufreq_update_util()`, and EAS through `perf_domain` and `sched_energy_enabled()`.

The header also bridges scheduler state with external kernel subsystems: cgroups and autogrouping through `struct task_group`, cpusets through affinity helpers, deadline admission through root-domain bandwidth, RT overload tracking through `cpupri`, NUMA balancing through NUMA helper declarations, RCU through domain and perf-domain lifetime, and tracing through scheduler tracepoint wrappers.

## Risks
The file is highly concurrency-sensitive. Incorrect lock ordering, missing `rq_pin_lock()`/`rq_unpin_lock()` pairing, stale runqueue clocks, or post-release task access after `__block_task()` can create races, lockdep failures, or use-after-migration bugs. `struct rq` layout is performance-critical and cacheline-sensitive; adding fields carelessly can affect hot scheduler paths.

Feature-gated stubs must match enabled-build semantics closely enough for common call sites. Divergence in disabled paths for schedstats, uclamp, sched_ext, EAS, hrtick, NUMA, or core scheduling can hide compile or runtime bugs. The scheduling-class callback contract is broad and lock-context-specific, so changing callback ordering, flags, or assumptions can break multiple classes. Root-domain and sched-domain pointers are RCU-protected; readers must respect preemption/RCU requirements.

## Test/Build Signals
Useful build signals include compiling with combinations of `CONFIG_SMP`, `CONFIG_CGROUP_SCHED`, `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_RT_GROUP_SCHED`, `CONFIG_SCHED_CORE`, `CONFIG_SCHED_CLASS_EXT`, `CONFIG_UCLAMP_TASK`, `CONFIG_NUMA`, `CONFIG_NUMA_BALANCING`, `CONFIG_SCHEDSTATS`, `CONFIG_PSI`, `CONFIG_CPU_FREQ`, `CONFIG_ENERGY_MODEL`, `CONFIG_SCHED_HRTICK`, and `CONFIG_PREEMPT_RT`. Sparse and lockdep builds are especially relevant because the header uses context annotations, lock guards, RCU dereferences, and lock ordering helpers.

Runtime signals come from booting SMP and non-SMP configurations, exercising policy changes, task migration, CPU hotplug, cpuset/cgroup moves, load balancing, RT/DL admission, scheduler tracepoints, nohz/full-dynticks behavior, and scheduler debug output. Any WARN from runqueue clock assertions, topology subset checks, lockdep, or `WARN_ON_ONCE()` helpers in this header should be treated as a high-priority scheduler correctness signal.
