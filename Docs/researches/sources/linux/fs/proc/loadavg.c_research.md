# Research: sources/linux/fs/proc/loadavg.c

## Purpose
Creates `/proc/loadavg`, reporting load averages, runnable thread counts, total thread count, and the current PID namespace cursor.

## Important APIs/data structures
`loadavg_proc_show()` formats the single proc record. It uses `get_avenrun()`, `LOAD_INT()`, `LOAD_FRAC()`, `nr_running()`, `nr_threads`, and `task_active_pid_ns(current)->idr`. `proc_loadavg_init()` registers a permanent single-show proc entry.

## Control flow
On read, the single-show callback snapshots the three avenrun values, formats them with fixed-point conversion, appends runnable/total task counts, and prints the PID namespace IDR cursor minus one. Initialization creates the file and marks its proc entry permanent.

## Dependencies
Depends on scheduler load average accounting, PID namespaces, seq_file, procfs, and internal proc permanence helpers.

## Integration points
The file is a root proc entry installed during fs initialization. User tools like uptime and monitoring agents consume its stable text format.

## Risks
The output format is an ABI. The last field is PID-namespace-relative and depends on IDR cursor behavior, which may not equal an existing PID. Statistics are snapshots and can be internally inconsistent under concurrent scheduling changes.

## Test/build signals
Build requires scheduler loadavg and procfs. Runtime signals include a readable `/proc/loadavg`, values matching scheduler activity, PID namespace-sensitive final field, and unchanged line format.
