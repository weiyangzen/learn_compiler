# Research: sources/linux/drivers/gpu/drm/i915/i915_config.h

## Purpose
`i915_config.h` declares the i915 fence-timeout configuration API and provides an inline helper for the generic timeout case.

## Important APIs/Data Structures
- Declares `unsigned long i915_fence_context_timeout(u64 context)`.
- Defines `static inline unsigned long i915_fence_timeout(void)`, which calls `i915_fence_context_timeout(U64_MAX)`.

## Control Flow
There is only inline delegation: callers of `i915_fence_timeout()` always pass a nonzero all-ones context to the context-aware timeout helper.

## Dependencies
- Includes Linux integer and limit headers for `u64` and `U64_MAX`.
- The implementation lives in `i915_config.c`.

## Integration Points
- Included by i915 wait/fence code that needs the configured timeout without knowing Kconfig conversion details.
- Separates the generic timeout helper from context-aware callers.

## Risks
- The inline helper assumes `U64_MAX` is an acceptable nonzero sentinel for generic timeout lookup.
- Any signature mismatch with `i915_config.c` breaks builds.

## Test/Build Signals
- Header users should compile without requiring additional includes for `u64` or `U64_MAX`.
- Functional behavior is validated through `i915_fence_context_timeout()` tests.
