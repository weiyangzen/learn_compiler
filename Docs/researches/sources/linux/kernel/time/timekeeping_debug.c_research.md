# Research: sources/linux/kernel/time/timekeeping_debug.c

## Purpose
`timekeeping_debug.c` provides debugfs and counter support for observing timekeeping suspend intervals and multigrain timestamp floor updates. It is diagnostic support rather than part of the primary time read/update path.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(unsigned long, timekeeping_mg_floor_swaps)`: per-CPU counter incremented when multigrain timestamp floor updates succeed.
- `sleep_time_bin[NUM_BINS]`: histogram buckets for suspend duration in seconds.
- `tk_debug_sleep_time_show()`: seq_file renderer for the `sleep_time` debugfs file.
- `tk_debug_account_sleep_time()`: records a suspend interval and emits deferred PM debug output.
- `timekeeping_get_mg_floor_swaps()`: sums the per-CPU floor-swap counters.

## Control Flow
At late init, `tk_debug_sleep_time_init()` creates `/sys/kernel/debug/sleep_time` through `debugfs_create_file()`. When timekeeping injects suspend sleep time, it calls `tk_debug_account_sleep_time()`, which maps `tv_sec` to a capped `fls()` bucket, increments that bucket, and logs the interval with millisecond precision. Reads of the debugfs file print only nonzero buckets.

## Dependencies
The file depends on debugfs, seq_file, suspend/PM logging, per-CPU data, and `timekeeping_internal.h`. Its functions are compiled when the debug configuration path in the internal header enables them.

## Integration Points
- `timekeeping.c` calls `tk_debug_account_sleep_time()` from sleep-time injection.
- `timekeeping_internal.h` declares the per-CPU counter and inline increment helper for multigrain timestamp code.
- Debug tooling and developers can inspect the sleep histogram through debugfs.

## Risks
- `sleep_time_bin` is a global array updated without explicit locking; concurrent suspend accounting is not expected to be a high-frequency path, but the counters are best-effort diagnostics.
- Bucket labels are power-of-two ranges based on seconds and cap at `NUM_BINS - 1`; very large sleep intervals lose precision.
- `timekeeping_get_mg_floor_swaps()` uses `data_race()` and returns an approximate diagnostic sum.

## Test/Build Signals
- Build with `CONFIG_DEBUG_FS` to include this functionality.
- Verify debugfs contains `sleep_time` after late init and that suspend/resume increments the expected bucket.
- Multigrain timestamp tests can check that floor-swap counters increase after successful `ktime_get_real_ts64_mg()` updates.
