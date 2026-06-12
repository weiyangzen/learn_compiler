# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_stats.h

## Purpose
Declares GT statistics APIs and small time helpers, with compile-time stubs when debugfs statistics are unavailable.

## Important APIs/data structures
Includes `xe_gt_stats_types.h`; declares init, print, clear, and increment functions under `CONFIG_DEBUG_FS`. Also provides `xe_gt_stats_ktime_us_delta` and `xe_gt_stats_ktime_get`.

## Control flow
Callers can always use the time helpers and increment API; when debugfs is disabled, init succeeds as a no-op, increments do nothing, and time helpers return zero-like values.

## Dependencies
Uses Linux ktime and forward declarations for GT and DRM printer.

## Integration points
Used by instrumentation sites that want low-overhead counters and elapsed-time accounting only when debugfs is enabled.

## Risks
Code that depends on nonzero timing must account for debugfs-disabled builds returning zero. Print/clear declarations are only present in debugfs builds.

## Test/build signals
Build both `CONFIG_DEBUG_FS=y` and disabled paths to ensure callers are guarded for print/clear and tolerate no-op increments.
