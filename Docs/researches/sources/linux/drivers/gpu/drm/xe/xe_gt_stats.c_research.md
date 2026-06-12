# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_stats.c

## Purpose
Implements per-GT debug statistics collection using per-CPU counters to avoid global atomic overhead on hot paths.

## Important APIs/data structures
Exports `xe_gt_stats_init`, `xe_gt_stats_incr`, `xe_gt_stats_print_info`, and `xe_gt_stats_clear`. Uses `struct xe_gt_stats` per CPU and a `stat_description[]` string table indexed by `enum xe_gt_stats_id`.

## Control flow
Init allocates per-CPU stats and registers DRM-managed cleanup. Increments add to the current CPU counter if the id is valid. Printing sums each counter over all possible CPUs. Clear zeroes all per-CPU structures.

## Dependencies
Depends on DRM managed cleanup, DRM printer, per-CPU allocation, and GT/device helpers.

## Integration points
The header compiles these APIs only for `CONFIG_DEBUG_FS`; debugfs/stat reporting code can print or clear the counters.

## Risks
`xe_gt_stats_clear` is intentionally racy if counters update concurrently and is intended for idle GPU use. String table order must match the enum order.

## Test/build signals
Build with `CONFIG_DEBUG_FS` to compile implementation. Runtime checks should increment representative counters, print totals, and clear while idle.
