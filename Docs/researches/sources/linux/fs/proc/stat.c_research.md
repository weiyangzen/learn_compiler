# Research: sources/linux/fs/proc/stat.c

## Purpose
Implements `/proc/stat`, the aggregate CPU, interrupt, context-switch, boot-time, process, runnable, blocked, and softirq statistics file.

## Important APIs/data structures
`get_idle_time()` and `get_iowait_time()` choose NO_HZ CPU idle/iowait time or fallback cpustat fields. `show_stat()` formats all records. `stat_proc_ops` uses read-iter seq output with a sized single-open buffer.

## Control flow
Reads aggregate possible-CPU counters for the global `cpu` line, then print per-online-CPU lines. The file computes total interrupts from per-CPU kstats plus architecture hooks, fills gaps in IRQ numbering with zeroes, applies time namespace boot-time adjustment, and prints softirq totals plus per-vector sums.

## Dependencies
Depends on CPU masks, kernel cpustat, IRQ stats, softirq stats, scheduler counters, process/fork counters, time namespaces, tick idle accounting, and proc/seq APIs.

## Integration points
Registered at `fs_initcall` as `/proc/stat`. Userspace monitoring tools consume this file as a primary system accounting interface.

## Risks
Output format and field order are stable ABI. Statistics are sampled without global synchronization, so totals can be slightly inconsistent. Buffer sizing must account for online CPUs and configured IRQ count.

## Test/build signals
Build coverage should include architecture IRQ stat hooks and time namespaces. Runtime signals include valid CPU lines, interrupt gaps represented by zeroes, namespace-adjusted `btime`, changing context/process counters, and successful large reads on systems with many CPUs or IRQs.
