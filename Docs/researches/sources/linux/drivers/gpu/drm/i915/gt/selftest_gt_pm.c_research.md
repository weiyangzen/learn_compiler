# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_gt_pm.c

## Purpose
Live and late GT PM selftests for timestamp clock calibration, RC6/RPS/LLC behavior, and suspend/resume state restoration.

## Important APIs/Data Structures
- `intel_gt_pm_live_selftests()`: registers normal GT PM live tests.
- `intel_gt_pm_late_selftests()`: registers late tests intended to run last.
- `live_gt_clocks()`: compares CS timestamp ticks against wall time and GT clock conversion helpers.
- `live_gt_resume()`: repeatedly exercises GT suspend/resume and validates RC6 and LLC state.
- Helpers `read_timestamp()`, `measure_clocks()`, `cmp_u32()`, and `cmp_u64()` support filtered timing measurement.

## Control Flow
`live_gt_clocks()` skips unknown clock frequencies and old platforms without CS timestamps. It holds a GT wakeref, takes forcewake, iterates supported engines, measures timestamp deltas over short interrupt-disabled delays, converts cycles to nanoseconds and wall time to expected cycles, then checks both conversions within tolerance.

`live_gt_resume()` loops until the selftest timeout. Each iteration performs suspend prepare and late suspend, verifies RC6 is disabled after suspend, resumes the GT, verifies RC6 is re-enabled when supported, and checks LLC state restoration.

The live suite also registers RC6 and RPS subtests from included subsystem selftest headers. The late suite runs `live_rc6_ctx_wa`, which is explicitly marked as potentially leaving the system in an undesirable state.

## Dependencies
- Engine timestamp registers and GT clock conversion utilities.
- GT suspend/resume, RC6, RPS, and LLC selftest helpers.
- Linux sort for filtered samples and forcewake/PM wakeref APIs.

## Integration Points
- Called by the broader i915 GT PM selftest registry.
- Validates state that engine PM, scheduling, and power-management code rely on across idle and suspend/resume transitions.
- Late selftests are separated so CI can run disruptive checks at the end.

## Risks
- Clock comparisons are tolerance-based and sensitive to interrupt latency, forcewake behavior, and timestamp quirks on older platforms.
- Repeated suspend/resume directly mutates GT PM state and can wedge initialization if restoration fails.
- Late RC6 context workaround tests can leave hardware state unsuitable for later tests.

## Test/Build Signals
- Runtime logs report timestamp cycles, converted time, expected cycles, and clock frequency.
- Failures report CS ticks not matching wall time, RC6 state not changing as expected, LLC not restored, or resume errors.
- Build signals include changes to RC6/RPS/LLC selftest entry points or GT clock utility APIs.
