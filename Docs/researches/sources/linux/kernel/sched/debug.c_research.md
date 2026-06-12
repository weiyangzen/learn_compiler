# Research: sources/linux/kernel/sched/debug.c

## Purpose
`debug.c` implements scheduler debugfs/proc reporting and runtime debug controls. It exposes scheduler feature toggles, tunables, sched-domain details, deadline server parameters, `/sys/kernel/debug/sched/debug`, sysrq scheduler dumps, and per-task `/proc/<pid>/sched` output.

## Important APIs/Data Structures
- `SEQ_printf()` abstracts output to either `seq_file` or console.
- `sched_feat_names[]`, `sched_feat_keys[]`, `sched_feat_show()`, and `sched_feat_write()` expose scheduler feature toggles.
- File operations cover `features`, `tunable_scaling`, optional dynamic preemption, verbose mode, sched debug, and deadline server runtime/period controls.
- `sched_init_debug()` creates the scheduler debugfs tree.
- `update_sched_domain_debugfs()` and `dirty_sched_domain_sysctl()` maintain per-CPU sched-domain debugfs directories.
- Printing helpers include `print_cfs_rq()`, `print_rt_rq()`, `print_dl_rq()`, `print_cpu()`, `sched_debug_header()`, `sysrq_sched_debug_show()`, and `proc_sched_show_task()`.
- `resched_latency_warn()` reports long need-resched latency with rate limiting.

## Control Flow
At late init, `sched_init_debug()` creates `/sys/kernel/debug/sched`, installs feature and tunable files, initializes sched-domain debugfs when verbose mode allows it, adds NUMA-balancing tunables when configured, creates the main read-only `debug` seq file, and creates per-CPU deadline server controls. Feature writes copy a short user string, parse optional `NO_`, update `sysctl_sched_features`, and enable or disable static keys under CPU and inode serialization.

Reading the main sched debug file uses a seq iterator where the first element prints a global header and subsequent elements print each online CPU. CPU output includes rq clocks, counters, CFS/RT/DL runqueue stats, and a scan of runnable tasks on that CPU. Sysrq uses the same print functions with console output and watchdog touches between CPUs. Per-task proc output prints scheduler entity timing, schedstats, PELT data, policy/priority, uclamp, deadline or fair slice details, optional SCX status, and NUMA stats.

Deadline server debugfs writes lock the target rq, validate runtime/period bounds, stop the server, apply new parameters through `dl_server_apply_params()`, restart it, and log enable/disable state changes.

## Dependencies
The file depends on debugfs, seq_file, scheduler internals, sched feature definitions from `features.h`, static keys, CPU hotplug read locks, sched-domain structures, cgroups/autogroup paths, NUMA balancing, PELT fields, schedstats, uclamp, deadline server APIs, dynamic preemption hooks, sysctl-backed scheduler tunables, NMI/softlockup watchdog helpers, and optional SCX.

## Integration Points
- Provides the user-visible debugfs scheduler interface under `/sys/kernel/debug/sched`.
- Procfs task reporting calls `proc_sched_show_task()` and reset logic calls `proc_sched_set_task()`.
- Sysrq scheduler dumps call `sysrq_sched_debug_show()`.
- Sched-domain rebuild code calls `update_sched_domain_debugfs()` and `dirty_sched_domain_sysctl()`.
- Deadline server controls call into `deadline.c` server stop/apply/start functions.

## Risks
Debug output walks global task lists and scheduler structures that can change concurrently; locking is selective to keep debug paths from disturbing scheduling too much. Feature toggles alter static keys and global scheduler behavior at runtime, so parsing and serialization must be strict. The cgroup path printing helper uses a shared buffer with a spin trylock and truncated fallback; mistakes can corrupt output. Deadline server debugfs writes can disable fair/ext server runtime, which the code warns may cause starvation. Verbose sched-domain debugfs can create large directory trees and must handle early calls before debugfs initialization.

## Test/Build Signals
Build coverage should include `CONFIG_SCHED_DEBUG`, `CONFIG_JUMP_LABEL`, `CONFIG_PREEMPT_DYNAMIC`, `CONFIG_NUMA_BALANCING`, `CONFIG_FAIR_GROUP_SCHED`, `CONFIG_CGROUP_SCHED`, `CONFIG_CFS_BANDWIDTH`, `CONFIG_UCLAMP_TASK`, `CONFIG_SCHED_CLASS_EXT`, and non-x86 builds. Runtime checks should read and write scheduler feature toggles, read the main sched debug file, trigger sysrq scheduler output, inspect `/proc/<pid>/sched`, rebuild sched domains with verbose mode, update fair/ext deadline server runtime and period within and outside valid bounds, and verify rate-limited resched latency warnings.
