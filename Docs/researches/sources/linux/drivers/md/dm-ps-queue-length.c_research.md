# Research: sources/linux/drivers/md/dm-ps-queue-length.c

## Purpose
`dm-ps-queue-length.c` implements the `queue-length` multipath path selector. It chooses the valid path with the fewest in-flight I/O requests and updates per-path queue length on start and completion callbacks.

## Important APIs/Data Structures
- `struct selector` holds valid and failed path lists plus a spinlock.
- `struct path_info` holds the `dm_path`, deprecated repeat count, and atomic `qlen`.
- `ql_add_path()` parses an optional repeat count and initializes per-path context.
- `ql_select_path()` scans valid paths and picks the smallest `qlen`.
- `ql_start_io()` increments `qlen`; `ql_end_io()` decrements it.
- `ql_status()` reports current queue length for info status and repeat count for table status.

## Control Flow
The selector is created with empty valid/failed lists. Paths are added to the valid list. Path failures move entries to `failed_paths`; reinstates move them back to valid tail. Selection holds the selector lock, scans valid paths until it finds an unloaded path or the minimum queue length, moves the chosen path to the tail for tie balancing, and returns its `dm_path`.

## Dependencies
It depends on `dm.h`, `dm-path-selector.h`, Linux atomics, lists, spinlocks, slab allocation, and module registration.

## Integration Points
The multipath core calls the registered path-selector callbacks. This selector depends on the multipath core calling `start_io` and `end_io` symmetrically for every I/O selected through it; otherwise `qlen` will drift and selection quality will degrade.

## Risks
Queue length is request-count based, not byte-count or latency based, so large and small I/O are weighted equally. Atomic counters can underflow if completion callbacks are unbalanced. Repeat counts greater than one are accepted in table syntax but forced down to one with a warning, so old configurations may not behave as historically expected.

## Test/Build Signals
Signals include module build, registration as `queue-length`, table/status output, balanced selection across equal idle paths, preference for lower in-flight counts, and correct path movement between valid and failed lists during path failure/reinstate events.
