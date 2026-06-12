# Research: sources/linux/fs/proc/softirqs.c

## Purpose
Creates `/proc/softirqs`, exposing per-CPU softirq counters.

## Important APIs/data structures
`show_softirqs()` formats the entire file, using `softirq_to_name[]` and `kstat_softirqs_cpu()`. `proc_softirqs_init()` registers a permanent single-show proc entry.

## Control flow
On read, the show callback prints a CPU header for each possible CPU, then iterates all `NR_SOFTIRQS` vectors and emits per-CPU counters. Initialization creates the file and marks its proc entry permanent.

## Dependencies
Depends on softirq names, kernel stat counters, CPU masks, procfs, seq_file, and internal proc permanence helper.

## Integration points
Installed as a root proc entry for diagnostics and monitoring. It reads counters maintained by interrupt/softirq accounting code.

## Risks
The output format is userspace-visible. It iterates possible CPUs, so offline CPUs can appear with counters. Counter snapshots are not synchronized across CPUs.

## Test/build signals
Build requires procfs and softirq accounting. Runtime signals include a readable `/proc/softirqs`, one row per softirq vector, one column per possible CPU, and counters changing under network/block/timer activity.
