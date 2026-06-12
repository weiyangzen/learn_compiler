# Research: sources/linux/arch/s390/appldata/appldata_os.c

## Purpose
This module collects OS-level statistics for the s390 appldata monitor stream, especially per-CPU utilization data plus runnable-thread and load-average information.

## Important APIs/Data Structures
The externally visible record format is `struct appldata_os_data`, which includes global counters and a flexible array of `struct appldata_os_per_cpu`. The module keeps the allocated record in `appldata_os_data` and registers through a static `struct appldata_ops ops`.

## Control Flow
Initialization computes the maximum record size using `num_possible_cpus()`, rejects configurations exceeding `APPLDATA_MAX_REC_SIZE`, allocates a DMA-capable buffer, fills metadata such as `per_cpu_size` and `cpu_offset`, and registers the collector. On each collection pass, `appldata_get_os_data()` increments `sync_count_1`, snapshots `nr_threads`, `nr_running()`, `nr_iowait()`, and load averages, then iterates over online CPUs to copy CPU-time counters converted to jiffies into the per-CPU array. If the number of online CPUs changes and therefore the active record size changes, the function updates the z/VM monitor stream by issuing a fresh start DIAG for the new size and a stop DIAG for the old size when the record is active. It then timestamps the record and increments `sync_count_2`.

## Dependencies
It depends on scheduler statistics, CPU hotplug topology, TOD clock access, appldata DIAG helpers, and the shared appldata base layer.

## Integration Points
This is the `APPLDATA_RECORD_OS_ID` producer used by the appldata framework. It is also the only listed appldata module that has to adapt its record size dynamically to the online CPU set.

## Risks
The dynamic-size behavior is the main complexity. The code must keep Linux-side buffer sizing and z/VM-side record size synchronized when CPUs come and go. Failure would leave the monitor stream reading the wrong binary layout. As with the other appldata records, the on-wire structure is an ABI and version-sensitive.

## Test/Build Signals
Successful registration, correct `/proc/appldata/os` control behavior, and sane per-CPU counters are the obvious signals. The size-limit check against `APPLDATA_MAX_REC_SIZE` is an important early-failure path on very large CPU configurations.
