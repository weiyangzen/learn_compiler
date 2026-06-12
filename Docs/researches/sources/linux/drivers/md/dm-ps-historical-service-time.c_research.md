# Research: sources/linux/drivers/md/dm-ps-historical-service-time.c

## Purpose
`dm-ps-historical-service-time.c` implements the `historical-service-time` device-mapper multipath path selector. It measures completed I/O service time, maintains a fixed-point exponential moving average per path, and selects paths based on estimated latency, outstanding request count, and stale-path probing.

## Important APIs/Data Structures
- `struct selector` holds valid/failed path lists, valid path count, spinlock, precomputed EMA weights, and threshold multiplier.
- `struct path_info` stores the path, repeat count, per-path lock, historical service time, stale deadline, last completion time, and outstanding request count.
- `hst_create()` parses optional base EMA weight and threshold multiplier.
- `hst_add_path()`, `hst_fail_path()`, and `hst_reinstate_path()` maintain path lists.
- `hst_select_path()` chooses the best valid path using `hst_compare()`.
- `hst_start_io()` and `hst_end_io()` update outstanding counts and measured history.

## Control Flow
Module init registers a path selector with `DM_PS_USE_HR_TIMER`, so the multipath core passes high-resolution start times into `end_io`. Selection scans valid paths under the selector lock and compares candidates. If service-time estimates are within threshold, it falls back to outstanding counts. If paths are stale and unloaded, it prefers probing them; if stale and loaded, it limits further preference. The chosen path is moved to the list tail to break ties fairly.

I/O start increments `outstanding`. I/O end computes service time from `ktime_get_ns()` and the submitted start time, serializes overlapping completions with `last_finish`, decrements outstanding, updates the fixed-point EMA with a time-bucketed weight, and sets `stale_after` to current finish time plus `valid_count * historical_service_time`.

## Dependencies
The file depends on the device-mapper path selector interface in `dm-path-selector.h`, dm logging helpers, block time accounting from the multipath core, Linux list/spinlock/slab/module APIs, and fixed-point math implemented locally.

## Integration Points
The multipath target calls the registered `create`, `add_path`, `select_path`, `start_io`, `end_io`, `status`, `fail_path`, and `reinstate_path` callbacks. Table status emits selector-level weight settings and per-path state for userspace diagnostics.

## Risks
The selector uses fixed-point arithmetic and has explicit overflow mitigation, but very large outstanding counts or service times can still reduce precision. Staleness logic deliberately sends probes to unused stale paths, which can surprise latency-sensitive workloads if a path is badly degraded. `valid_count` changes under the selector lock, while per-path fields have their own locks; future changes must preserve that split.

## Test/Build Signals
Build signals are successful module compilation and path-selector registration. Functional tests should create a multipath map using `historical-service-time`, verify table/status output, inject path failure/reinstate events, and observe path preference changing as synthetic service times and outstanding counts vary.
