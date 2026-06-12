# Research: sources/linux/drivers/md/dm-ps-service-time.c

## Purpose
`dm-ps-service-time.c` implements the `service-time` multipath selector. It estimates the service time for a new I/O from each path’s current in-flight byte count and configured relative throughput, then selects the path with the lowest estimated service time.

## Important APIs/Data Structures
- `struct selector` holds valid and failed lists with a spinlock.
- `struct path_info` stores a path, repeat count, relative throughput, and atomic in-flight byte count.
- `st_add_path()` parses optional repeat count and relative throughput.
- `st_compare_load()` compares two paths using `(in_flight + incoming) / relative_throughput` without division.
- `st_select_path()` scans valid paths and chooses the best load estimate.
- `st_start_io()`/`st_end_io()` add/subtract `nr_bytes` from in-flight size.

## Control Flow
Path setup clamps deprecated repeat counts to one and validates relative throughput in the range 0 to 100. Selection scans all valid paths under the selector lock. Equal throughput falls back to smaller in-flight size; equal load or zero throughput prefers the nonzero or higher-throughput path; otherwise cross multiplication compares estimated service time while avoiding overflow by shifting large sizes.

## Dependencies
The file depends on `dm.h`, `dm-path-selector.h`, Linux atomics/lists/spinlocks/slab/module APIs, and multipath start/end callbacks for byte accounting.

## Integration Points
The multipath target invokes this selector by name `service-time`. Userspace can tune path `relative_throughput` in the table, and status exposes current in-flight size plus throughput for info output.

## Risks
The selector models throughput only from static relative values and current in-flight bytes; it does not measure actual latency. Atomic in-flight size uses `atomic_t`, so extremely large outstanding byte totals could overflow on platforms where `atomic_t` is 32-bit. Relative throughput zero intentionally suppresses a path while positive-throughput paths exist, which can look like starvation by design.

## Test/Build Signals
Signals include module build/registration, table parsing for one or two path args, status output, preference for idle or higher-throughput paths, correct byte accounting over start/end callbacks, and path fail/reinstate movement.
