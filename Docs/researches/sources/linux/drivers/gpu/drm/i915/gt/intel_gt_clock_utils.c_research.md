# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_clock_utils.c

## Purpose
This file derives GT timestamp clock frequency/period and converts between GT clock or PM intervals and nanoseconds.

## Important APIs/data structures
Public APIs are `intel_gt_init_clock_frequency`, debug-only `intel_gt_check_clock_frequency`, `intel_gt_clock_interval_to_ns`, `intel_gt_pm_interval_to_ns`, `intel_gt_ns_to_clock_interval`, and `intel_gt_ns_to_pm_interval`. It fills `gt->clock_frequency` and `gt->clock_period_ns`.

## Control flow
Frequency detection selects a platform path: Gen11+ reads CTC/RPM configuration or timestamp override, Gen9 uses CTC/timestamp override or fixed crystal values, Gen6 uses 12.5 MHz, Gen5/G4x/Gen4 use documented or empirically adjusted fixed formulas, and older platforms return zero. Initialization stores the frequency, handles an Icelake CTX_TIMESTAMP exception, and logs wrap timing. Conversion helpers use integer multiply/divide; PM intervals are 16 GT clocks, with Gen6 rounded to multiples of 25.

## Dependencies
It depends on `i915_drv.h`, `i915_freq.h`, `i915_reg.h`, `intel_gt.h`, `intel_gt_clock_utils.h`, `intel_gt_print.h`, and `intel_gt_regs.h`.

## Integration points
GT MMIO init calls clock initialization. PM/debugfs and RPS code use interval conversions and frequency dumps. Resume sanitization can check for unexpected clock changes under debug builds.

## Risks
Clock register interpretation is platform-specific; wrong CTC source handling produces incorrect timestamp scaling and PM thresholds. `clock_frequency == 0` would make conversion helpers unsafe if called.

## Test/build signals
Build coverage validates register symbols. Runtime signals include GT trace frequency output, stable debug clock checks, correct RPS timing behavior, and absence of divide-by-zero paths on supported hardware.
