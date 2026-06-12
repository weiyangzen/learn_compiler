# Research: sources/linux/kernel/sched/build_utility.c

## Purpose
`build_utility.c` is an aggregate scheduler compilation unit for scheduler utilities and support subsystems. It groups clock, debugging, waits, load average, topology, priority helpers, PSI, membarrier, CPU isolation, and optional autogroup code into one build unit for efficiency.

## Important APIs and Data Structures
- It includes scheduler-facing headers for clock, cputime, debug, isolation, load average, nohz, mm, rseq API, task stack, cpufreq, cpumask, cpuset, debugfs, energy model, hash tables, IRQ, kobjects, membarrier, mempolicy, NMI, procfs, PSI, ptrace, sched clock, security, spinlocks, swait, timekeeping, wait APIs, and workqueues.
- Internal headers include `sched.h`, `sched-pelt.h`, `stats.h`, and `autogroup.h`.
- Included source modules are `clock.c`, optional `cpuacct.c`, optional cpufreq files, `debug.c`, optional `stats.c`, `loadavg.c`, `completion.c`, `swait.c`, `wait_bit.c`, `wait.c`, `cpupri.c`, `stop_task.c`, `topology.c`, optional `core_sched.c`, optional `psi.c`, optional `membarrier.c`, optional `isolation.c`, and optional `autogroup.c`.

## Control Flow
The wrapper has no direct runtime logic. Compilation proceeds by including common headers followed by utility source files in a fixed order. Kconfig symbols decide which optional utility implementations are part of the translation unit.

## Dependencies
It depends on Kconfig symbols including `CONFIG_CGROUP_CPUACCT`, `CONFIG_CPU_FREQ`, `CONFIG_CPU_FREQ_GOV_SCHEDUTIL`, `CONFIG_SCHEDSTATS`, `CONFIG_SCHED_CORE`, `CONFIG_PSI`, `CONFIG_MEMBARRIER`, `CONFIG_CPU_ISOLATION`, and `CONFIG_SCHED_AUTOGROUP`. The included `.c` files must remain compatible as one translation unit.

## Integration Points
The scheduler Makefile builds this wrapper as `build_utility.o`. It pulls in the concrete implementations for files in this work item such as `clock.c`, `completion.c`, and `autogroup.c`.

## Risks
Direct `.c` inclusion means source ordering and static symbol names matter. A local include or macro change can affect many scheduler utility modules at once. Optional config combinations can expose missing declarations only in specific builds. Instrumentation flags applied to `build_utility.o` affect every included utility module.

## Test and Build Signals
Primary signals are successful compilation of `build_utility.o` under representative scheduler configs and absence of duplicate symbol or missing declaration errors. Runtime validation is delegated to the included implementations: scheduler clock behavior, wait/completion semantics, load average, topology, PSI, membarrier, isolation, and autogroup behavior.
