# Research: sources/linux/drivers/md/dm-stats.h

## Purpose
`dm-stats.h` declares the public internal interface for DM statistics. It defines the per-mapped-device stats container, per-I/O auxiliary data, lifecycle functions, message dispatcher, I/O accounting hook, and small inline helpers used by DM request and bio paths.

## Important APIs/Data Structures
- `struct dm_stats` contains the protecting mutex, list of `struct dm_stat` regions, per-CPU last-position pointer, and a `precise_timestamps` flag.
- `struct dm_stats_aux` carries per-I/O merge and precise timestamp state between start and completion accounting.
- `dm_statistics_init()` and `dm_statistics_exit()` initialize and tear down global statistics state.
- `dm_stats_init()` and `dm_stats_cleanup()` initialize/clean one mapped device's stats state.
- `dm_stats_message()` handles userspace `@stats_*` messages.
- `dm_stats_account_io()` records start/end I/O events.
- `dm_stats_used()` and `dm_stats_record_start()` are fast inline helpers for hot I/O paths.

## Control Flow
The header itself has no complex control flow. `dm_stats_used()` checks whether the region list is nonempty so callers can avoid work on the hot path. `dm_stats_record_start()` samples `ktime_get()` into `aux->duration_ns` only when any active region requires precise timestamps.

## Dependencies
The header includes Linux types, mutex, and list definitions. It forward-declares `struct mapped_device`; concrete region internals live only in `dm-stats.c`.

## Integration Points
- Embedded in `struct mapped_device` through DM core and used by request/bio accounting paths.
- Included by `dm-rq.h` and consumed by `dm-rq.c` for request-based accounting.
- Message handling from DM core reaches `dm_stats_message()`.

## Risks
- `dm_stats_used()` reads the list without locking; callers rely on broader RCU/list lifetime rules in `dm-stats.c`.
- `dm_stats_record_start()` must be called early enough for precise end accounting to compute duration.
- Any change to `struct dm_stats_aux` affects all I/O hot paths that carry the auxiliary object.

## Test/Build Signals
- Successful build proves callers see consistent prototypes and structures.
- Precise timestamp tests should confirm `dm_stats_record_start()` is invoked before completion accounting.
- Empty stats-list I/O should avoid accounting overhead through `dm_stats_used()`.
