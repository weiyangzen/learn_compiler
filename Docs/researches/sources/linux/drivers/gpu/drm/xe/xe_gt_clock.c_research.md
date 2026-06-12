# Research: sources/linux/drivers/gpu/drm/xe/xe_gt_clock.c

## Purpose
`xe_gt_clock.c` initializes GT timestamp/reference clock information from hardware registers and converts GT clock intervals to milliseconds.

## Important APIs and Data Structures
The public APIs are `xe_gt_clock_init` and `xe_gt_clock_interval_to_ms`. The implementation reads `RPM_CONFIG0`, decodes `RPM_CONFIG0_CRYSTAL_CLOCK_FREQ_MASK` and `RPM_CONFIG0_CTC_SHIFT_PARAMETER_MASK`, and stores `gt->info.timestamp_base` and `gt->info.reference_clock`.

## Control Flow
Initialization reads the crystal clock selector, maps it to a frequency and timestamp base, adjusts the reference clock by the CTC shift parameter, and records it in GT info. Interval conversion multiplies tick count by milliseconds per second and divides by `reference_clock`.

## Dependencies
The file depends on math64 helpers, GT register definitions, GT types, GT logging, and MMIO reads.

## Integration Points
`xe_gt.c` calls `xe_gt_clock_init` during all-forcewake initialization after GT registers are accessible. Consumers of GT timestamp counters use `xe_gt_clock_interval_to_ms` for duration reporting.

## Risks
An invalid crystal clock field logs a warning and leaves frequency/reference clock zero, which can later make interval conversion unsafe if not guarded by platform expectations. Initialization must happen before consumers rely on `gt->info.reference_clock`.

## Test and Build Signals
Runtime signals include correct decoded reference clock on supported platforms, warning logs for invalid `RPM_CONFIG0` crystal selectors, and sane millisecond conversion in tests or debug output using GT timestamps.
