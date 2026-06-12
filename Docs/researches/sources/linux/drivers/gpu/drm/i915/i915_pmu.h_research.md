# Research: sources/linux/drivers/gpu/drm/i915/i915_pmu.h

## Purpose
`i915_pmu.h` declares the i915 PMU state and lifecycle hooks used to expose i915 metrics through Linux perf. It also defines the internal event bit layout used to track which sampled counters are enabled.

## Important APIs/data structures
- `enum i915_pmu_tracked_events` enumerates non-engine events that need enable/disable tracking: actual frequency, requested frequency, and RC6 residency.
- Sampler indices identify current actual frequency, requested frequency, RC6 residency, and last reported RC6 values.
- `I915_PMU_MAX_GT` fixes the tracked GT slots at 2.
- `I915_ENGINE_SAMPLE_COUNT` and `I915_PMU_MASK_BITS` define enable-mask/refcount sizing for engine samples plus per-GT tracked events.
- `struct i915_pmu_sample` stores one current sampled value.
- `struct i915_pmu` embeds `struct pmu`, registration state, PMU name, spinlock, unparked mask, sampling timer, enable mask, previous timer timestamp, event refcounts, sampled counters, RC6 sleep timestamps, IRQ count, and sysfs attribute storage.
- When `CONFIG_PERF_EVENTS` is enabled, the header declares register/unregister and GT park/unpark hooks; otherwise it provides no-op inline stubs.

## Control flow
- The header itself has no executable flow except for config-dependent stubs.
- Callers can unconditionally call `i915_pmu_register`, `i915_pmu_unregister`, `i915_pmu_gt_parked`, and `i915_pmu_gt_unparked`; the preprocessor selects real or no-op behavior.
- The implementation uses the defined masks and counts to map perf event configs onto `enable` bits and `enable_count` slots.

## Dependencies
- Includes Linux hrtimer, perf event, spinlock type, and i915 UAPI definitions.
- Forward declares `struct drm_i915_private` and `struct intel_gt`.

## Integration points
- Included by `i915_pmu.c` for implementation and by broader i915 lifecycle/GT PM code for hook declarations.
- `struct drm_i915_private` embeds `struct i915_pmu`, so `pmu_to_i915` in the implementation can recover the device container.
- GT park/unpark paths rely on this header to notify PMU sampling state without depending on perf internals when perf events are disabled.

## Risks
- `I915_PMU_MAX_GT` and mask sizing must match the implementation's assumptions. Hardware with more tracked GTs would require revisiting array sizes and config encoding.
- Event bit layout is shared implicitly with UAPI encoding helpers; changing counts or ordering can break enable-mask handling.
- Stub behavior means builds without perf events silently omit PMU registration, so callers must not depend on side effects.

## Test/build signals
- Compile with and without `CONFIG_PERF_EVENTS` to validate both real declarations and no-op stubs.
- Runtime perf tests should confirm the number of exposed GT-specific events matches the tracked GT assumptions.
- Static checks should verify `enable_count` size remains aligned with `I915_PMU_MASK_BITS`.
