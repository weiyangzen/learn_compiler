# Research: sources/linux/drivers/gpu/drm/i915/Kconfig.debug

## Purpose
- Defines expert-only debugging and self-test configuration options for the i915 DRM driver.
- Controls warnings-as-errors, debug-only user APIs, extra GEM/MMIO/runtime PM checks, tracing, selftests, and vblank/debug instrumentation.

## Important APIs/Data Structures
- `DRM_I915_WERROR` adds `-Werror` for i915 builds under expert, non-compile-test configs.
- `DRM_I915_DEBUG` is an aggregate developer option selecting DEBUG_FS, ref tracking, stack tracing, DP AUX chardev, VGEM, KUnit/test exports, sw sync, selftests, and multiple i915 debug options.
- More targeted options include replay GPU hangs API, debug MMIO, debug GEM once/fatal behavior, GEM error logging, GEM/GTT tracing, sw-fence debug/DAG checks, GuC debug, selftest and broken selftest, low-level tracepoints, vblank evade warnings, runtime PM debug, and wakeref debug.

## Control Flow
- No runtime code lives here, but enabled symbols compile extra checks, expose debug APIs, select tracing/test helpers, and set default behavior for i915 module parameters.

## Dependencies
- Depends on `DRM_I915`, `EXPERT`, and, for several options, non-`COMPILE_TEST` or other debug/test infrastructure.
- Selects kernel subsystems such as DEBUG_FS, TRACING, DEBUG_OBJECTS, STACKDEPOT, KUNIT, fault injection, and DRM test helpers.

## Integration Points
- Sourced from the main i915 Kconfig under the expert debugging menu.
- Feeds Makefile conditionals for debugfs, selftests, header tests, tracing, and warning policy.

## Risks
- Debug options can significantly change runtime behavior, timing, and failure mode, including fatal assertions and high logging volume.
- Selecting unstable replay APIs requires an additional boot/module parameter and must not be treated as stable UAPI.
- Werror is intentionally kept out of broad compile-test configs because it can make unrelated warning churn break builds.

## Test/Build Signals
- Useful build coverage includes `DRM_I915_DEBUG=y`, `DRM_I915_SELFTEST=y`, targeted tracing options, and `DRM_I915_WERROR=y` developer builds.
- Runtime signals include debugfs nodes, selftest execution via module parameters, tracepoint availability, and additional WARN/BUG behavior in debug paths.
