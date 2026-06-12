# Research: sources/linux/include/linux/kernel_stat.h

## Purpose
`kernel_stat.h` declares per-CPU kernel accounting structures and helpers for CPU time, interrupts, softirqs, context switches, and process time accounting.

## Important APIs and Data Structures
`enum cpu_usage_stat` enumerates CPU time buckets such as user, nice, system, softirq, IRQ, idle, iowait, steal, guest, guest nice, and optional force idle. `struct kernel_cpustat` stores time counters and `struct kernel_stat` stores IRQ and softirq counts. Per-CPU symbols are `kstat` and `kernel_cpustat`.

## Control Flow
Interrupt and softirq paths increment per-CPU counters. Readers fetch per-CPU stats with `kstat_cpu()`/`kcpustat_cpu()` or current-CPU pointers. Virtual CPU accounting configurations either compute fields dynamically or read stored counters directly. Tick accounting routes through `account_process_tick()` or `vtime_flush()`.

## Dependencies
The header depends on SMP, threads, percpu, interrupt, scheduler, vtime, and architecture IRQ definitions.

## Integration Points
`/proc/stat`, scheduler accounting, IRQ accounting, virtual CPU accounting, and performance monitoring use these declarations.

## Risks
`kstat_this_cpu` and `kcpustat_this_cpu` require preemption disabled to be meaningful. Counter snapshots differ with virtual accounting mode. Optional scheduler-core force-idle changes the stat array shape.

## Test/Build Signals
Build signals include SMP, generic IRQ snapshot, virtual CPU accounting native/generic, and scheduler core configurations. Runtime signals include correct `/proc/stat`, IRQ totals, context-switch counts, and CPU accounting under tick and vtime modes.
