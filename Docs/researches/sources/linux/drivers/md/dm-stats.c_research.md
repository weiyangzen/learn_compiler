# Research: sources/linux/drivers/md/dm-stats.c

## Purpose
`dm-stats.c` implements device-mapper I/O statistics regions and the `@stats_*` message interface. It lets userspace create sector ranges divided into entries, optionally with precise timestamps and histograms, then account start/end I/O against those regions using per-CPU counters and RCU-protected region lists.

## Important APIs/Data Structures
- `struct dm_stat` describes one statistics region: id, flags, sector range, step size, histogram boundaries, program/aux strings, allocation sizes, per-CPU counter arrays, and per-entry shared state.
- `struct dm_stat_percpu` holds read/write sectors, I/Os, merges, ticks, in-flight time, queue time, and optional histogram buckets.
- `struct dm_stat_shared` holds atomic in-flight counters, a timestamp, and a temporary aggregate buffer used while printing/clearing.
- `struct dm_stats_last_position` tracks per-CPU previous I/O end sector and direction for merge counting.
- Public entry points are `dm_stats_init()`, `dm_stats_cleanup()`, `dm_stats_account_io()`, `dm_stats_message()`, `dm_statistics_init()`, and `dm_statistics_exit()`.

## Control Flow
Initialization sets up the region list, mutex, precise timestamp flag, and per-CPU last-position state. Creating a region validates range/step, computes entry counts, checks overflow and global memory limits, allocates shared/per-CPU/histogram storage, suspends and resumes the mapped device around list insertion so the initial statistics are exact, assigns the first available id, and enables the global stats static branch.

I/O accounting calls `dm_stats_account_io()` at start and end. On start it marks merge state using the current CPU's last position and direction. Under RCU, each active region overlapping the I/O is split into entry-sized fragments by `__dm_stat_bio()`. `dm_stat_for_entry()` updates in-flight counters on start, and on end decrements in-flight, adds sectors/I/Os/merges/ticks, and increments the proper histogram bucket. Precise timestamp regions use nanoseconds from `ktime_get()`, otherwise jiffies are converted for output.

Message handling dispatches `@stats_create`, `@stats_delete`, `@stats_clear`, `@stats_list`, `@stats_print`, `@stats_print_clear`, and `@stats_set_aux`. Printing aggregates all per-CPU counters into each entry's temporary shared buffer, emits the region counter line, and optionally clears by subtracting the aggregate from the current CPU's counters. Deletion removes a region with `list_del_rcu()` and chooses synchronous or callback-based freeing depending on whether vmalloc-backed memory is involved.

## Dependencies
The file depends on `dm-core.h` for mapped-device helpers, suspend/resume callbacks, size access, static keys, and message buffer helpers, and on `dm-stats.h` for public structs. It uses RCU lists, per-CPU allocation, atomics, vmalloc/kmalloc fallback allocation, NUMA node hints, and kernel time conversion APIs.

## Integration Points
- `dm-rq.c` and bio-based DM core call `dm_stats_account_io()` around I/O lifecycle.
- `dm-stats.h` exposes `dm_stats_record_start()` so precise timestamp start times can be captured in per-I/O auxiliary data.
- `dm_stats_message()` is part of mapped-device message handling and returns `2` when the message is not a stats command.
- Module parameter `stats_current_allocated_bytes` exposes global stats memory usage.

## Risks
- Memory use can be large for many regions, entries, CPUs, and histograms; global accounting prevents excessive allocation but relies on correct free paths.
- Accounting is intentionally racy on 64-bit for performance and uses IRQ locking on 32-bit to avoid torn counter updates.
- Deleting regions with vmalloc-backed memory requires expedited RCU synchronization because vfree cannot run in an RCU callback.
- Histogram parser requires strictly increasing boundaries; bad parsing must free partial allocations.
- Region creation suspends the mapped device after memory allocation, so callback correctness is required to avoid leaving devices suspended.

## Test/Build Signals
- Build validates message parser dependencies and stats static-key integration.
- Functional tests should create/list/print/clear/delete regions with fixed steps, divisor-based steps, program filters, precise timestamps, and histograms.
- I/O tests should show in-flight counters increase at start and read/write counters increase at completion.
- Memory leak checks should leave `stats_current_allocated_bytes` at zero after all regions are deleted and statistics exit runs.
