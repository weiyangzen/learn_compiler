# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_clock.h

## Purpose
`xe_gt_clock.h` declares GT clock initialization and interval conversion helpers.

## Important APIs and Data Structures
The header forward-declares `struct xe_gt` and declares `xe_gt_clock_init(struct xe_gt *gt)` plus `xe_gt_clock_interval_to_ms(struct xe_gt *gt, u64 count)`.

## Control Flow
GT init calls the initialization helper once hardware MMIO is accessible. Later users call the conversion helper with sampled GT clock ticks.

## Dependencies
Only `linux/types.h` is included for `u64`, keeping the header lightweight.

## Integration Points
`xe_gt.c` consumes init. Any GT statistics, timestamps, or telemetry code can consume interval conversion.

## Risks
The conversion helper assumes `gt->info.reference_clock` was initialized and nonzero.

## Test and Build Signals
Compilation verifies lightweight inclusion. Runtime validation is sane conversions after GT init.
