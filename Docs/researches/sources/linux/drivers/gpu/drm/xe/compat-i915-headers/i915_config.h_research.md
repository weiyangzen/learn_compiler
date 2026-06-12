# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/i915_config.h

## Purpose
This compatibility header supplies the i915-style `i915_fence_timeout()` helper for display code built inside the Xe driver.

## Important APIs/data structures
- `i915_fence_timeout()` returns `MAX_SCHEDULE_TIMEOUT`, effectively disabling a finite timeout for callers that expect the i915 helper.
- The function includes `<linux/sched.h>` for the timeout constant.

## Control flow
The inline function has trivial control flow: every call returns the same kernel timeout value.

## Dependencies
It depends on the Linux scheduler timeout definitions. It has no Xe-specific includes.

## Integration points
i915 display code compiled under Xe can call `i915_fence_timeout()` without carrying a full i915 configuration object.

## Risks
Using an infinite timeout can hide hangs if a caller expected a bounded fence wait. The compatibility layer is intentionally minimal and should not grow unrelated i915 configuration state unless Xe display users require it.

## Test/build signals
Successful Xe display builds that include i915 display sources are the main signal. Runtime signal is absence of missing-symbol errors and correct behavior of fence wait paths that use this timeout.
