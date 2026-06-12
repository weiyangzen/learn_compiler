# Research: sources/linux/include/drm/drm_util.h

## Purpose
`drm_util.h` is an internal DRM utility header for small macros and inline helpers that do not fit elsewhere.

## Important APIs/Data Structures
The header defines `EXPORT_SYMBOL_FOR_TESTS_ONLY()`, which expands to `EXPORT_SYMBOL()` only when `CONFIG_DRM_EXPORT_FOR_TESTS` is enabled. It also defines `drm_can_sleep()`, a deprecated helper that returns false in atomic context, kgdb master context, or when IRQs are disabled.

## Control Flow
`drm_can_sleep()` checks execution context and returns whether sleeping is likely permitted. The export macro controls symbol visibility at compile time for DRM self-tests.

## Dependencies
The header depends on Linux interrupt, kgdb, preempt, SMP, and utility macro headers.

## Integration Points
`EXPORT_SYMBOL_FOR_TESTS_ONLY()` integrates DRM internals with drmselftests. `drm_can_sleep()` may still be used by legacy code paths that choose between sleepable and atomic behavior.

## Risks
The header explicitly says `drm_can_sleep()` should not be used in new code and that atomic-context detection may not work reliably. Treating it as authoritative can introduce sleeping-in-atomic bugs.

## Test/Build Signals
Build coverage should include `CONFIG_DRM_EXPORT_FOR_TESTS` enabled and disabled. Behavioral checks for `drm_can_sleep()` are limited because context detection is best-effort; callers should instead be audited away from this helper.
