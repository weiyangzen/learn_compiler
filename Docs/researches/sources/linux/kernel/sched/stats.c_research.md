# Research: sources/linux/kernel/sched/stats.c

## Purpose
`stats.c` implements scheduler statistics accounting helpers and the `/proc/schedstat` seq-file output. It updates per-task or per-entity wait, sleep, block, and iowait statistics, emits scheduler stat tracepoints, and exposes runqueue and sched-domain counters in a versioned proc format.

## Important APIs/Data Structures
The exported-to-scheduler helpers are `__update_stats_wait_start()`, `__update_stats_wait_end()`, and `__update_stats_enqueue_sleeper()`. They operate on `struct rq`, `struct task_struct`, and `struct sched_statistics`. Accounting fields include `wait_start`, `wait_max`, `wait_count`, `wait_sum`, `sleep_start`, `sleep_max`, `block_start`, `block_max`, `sum_sleep_runtime`, `sum_block_runtime`, `iowait_sum`, and `iowait_count`.

The proc interface uses `SCHEDSTAT_VERSION`, `show_schedstat()`, `schedstat_start()`, `schedstat_next()`, `schedstat_stop()`, and `schedstat_sops`. It reads `struct rq` fields such as `yld_count`, `sched_count`, `sched_goidle`, `ttwu_count`, `ttwu_local`, `rq_cpu_time`, and `rq_sched_info`, plus `struct sched_domain` load-balance counters such as `lb_count`, `lb_balanced`, imbalance buckets, active-balance counters, and wakeup-move counters.

## Control Flow
Wait accounting starts by recording the current `rq_clock()`. If a task and a previous wait timestamp exist, `__update_stats_wait_start()` stores an accumulated delta so wait time can survive migration adjustment. `__update_stats_wait_end()` computes the elapsed wait time; if the task is migrating, it preserves the delta in `wait_start` and returns. Otherwise it emits `trace_sched_stat_wait()`, updates max/count/sum, and clears `wait_start`.

Sleeper accounting checks `sleep_start` and `block_start` independently. For each nonzero timestamp it computes a nonnegative delta against `rq_clock()`, updates maxima and sums, clears the start timestamp, and emits latency accounting/tracepoints when a task is provided. Blocked iowait tasks additionally update iowait sum/count and emit `trace_sched_stat_iowait()`.

The proc seq iterator emits a header at logical position zero and then maps subsequent positions to online CPUs using `cpu_online_mask`. `show_schedstat()` prints one `cpuN` line per online CPU and then, under RCU read-side protection, iterates that CPU's sched-domain chain with `for_each_domain()` to print `domainN` lines.

## Dependencies
The file includes `sched.h`, which provides scheduler internals, `rq_clock()`, `cpu_rq()`, `for_each_domain()`, schedstat macros, tracepoint helpers, cpumask formatting, RCU helpers, and proc/seq-file types. It depends on the fields present when `CONFIG_SCHEDSTATS` and sched-domain support are enabled.

## Integration Points
The accounting helpers are called from scheduler enqueue/dequeue and wakeup paths through declarations in `stats.h`. Their tracepoints integrate with scheduler tracing and latency accounting. The `/proc/schedstat` setup is registered with `subsys_initcall(proc_schedstat_init)`, making scheduler statistics visible to user space as a kernel proc file.

## Risks
The accounting code assumes valid runqueue clocks and scheduler locking from callers. A missing clock update or lock can produce invalid deltas. Migrating tasks require special handling; clearing `wait_start` too early would lose pre-migration wait time. Proc output is versioned, so changing field order, meaning, or count requires bumping `SCHEDSTAT_VERSION`. The seq iterator uses encoded pointer values for header and CPU positions; off-by-one mistakes would misreport CPUs or skip hotplugged online CPUs.

## Test/Build Signals
Build signals include compiling with `CONFIG_SCHEDSTATS` and proc support enabled, plus configurations where scheduler tracepoints are active. Runtime checks include reading `/proc/schedstat`, confirming the `version 17` header and per-online-CPU output, exercising task wakeups, sleeps, blocking I/O waits, migration, and load balancing, and verifying scheduler stat tracepoints report plausible nonnegative deltas.
