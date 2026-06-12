# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_pm.h

## Purpose
This header defines inline runtime-PM helpers for i915 engines and declares engine PM initialization/reset functions.

## Important APIs/Data Structures
- Awake/reference helpers: `intel_engine_pm_is_awake()`, `intel_engine_pm_get()`, `intel_engine_pm_get_if_awake()`, `intel_engine_pm_put()`, `intel_engine_pm_put_async()`, `intel_engine_pm_put_delay()`, and `intel_engine_pm_flush()`.
- "Might" helpers handle both physical and virtual engines while also touching GT PM: `intel_engine_pm_might_get()` and `intel_engine_pm_might_put()`.
- `intel_engine_create_kernel_request()` wraps kernel-context request creation with an engine PM wakeref.
- Declarations: `intel_engine_init__pm()` and `intel_engine_reset_pinned_contexts()`.

## Control Flow
Most helpers forward to `intel_wakeref` APIs. Virtual-engine "might" helpers iterate over physical engines in the virtual mask. `intel_engine_create_kernel_request()` explicitly gets and puts an engine wakeref around `i915_request_create()` to serialize with engine PM barrier use of the kernel context.

## Dependencies
- Includes i915 request, engine types, wakeref, GT, and GT PM headers.
- Relies on virtual-engine detection and engine masks from engine types/helpers.

## Integration Points
- Used by context pinning, SSEU remote updates, breadcrumbs, heartbeat, engine idle checks, and parking/unparking code.
- The kernel-request wrapper is the safe entry point for code that submits driver-internal work on the kernel context outside the PM barrier.

## Risks
- Missing PM gets around kernel-context use can race with `__engine_park()`.
- Virtual-engine PM accounting must cover all physical siblings in `engine->mask`.
- Async puts mean callers must use flush/wait helpers when teardown requires quiescence.

## Test/Build Signals
- Compile-time inlining exposes missing type definitions.
- PM selftests in `intel_engine_pm.c` cover the behavior.
- Wakeref assertions in PM infrastructure catch imbalance in debug builds.
