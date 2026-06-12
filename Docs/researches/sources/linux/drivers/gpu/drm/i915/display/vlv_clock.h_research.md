# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_clock.h

## Purpose

This header declares Valleyview/Cherryview display clock readout helpers and provides zero-return inline stubs when the i915 implementation is not being built.

## Important APIs/Data Structures

- Declared when `I915` is defined:
  - `vlv_clock_get_hpll_vco(struct drm_device *drm)`
  - `vlv_clock_get_hrawclk(struct drm_device *drm)`
  - `vlv_clock_get_czclk(struct drm_device *drm)`
  - `vlv_clock_get_cdclk(struct drm_device *drm)`
  - `vlv_clock_get_gpll(struct drm_device *drm)`
- Inline fallback implementations return `0` for all helpers when `I915` is not defined.
- The only forward-declared type is `struct drm_device`.

## Control Flow

The header contains only conditional compilation. With `I915`, callers link to the implementations in `vlv_clock.c`. Without `I915`, callers compile against inline no-op functions that return zero.

## Dependencies

The header has no includes and depends only on a forward declaration of `struct drm_device`. The implementation depends on CCK sideband access and display state definitions.

## Integration Points

- VLV/CHV display code can include this header to query clock values without taking a direct dependency on the implementation details.
- Non-i915 builds can include the header safely because the fallback stubs avoid unresolved symbols.

## Risks

- The zero-return stubs are safe for compilation but not meaningful clock values. Callers must avoid treating zero as a valid hardware frequency in non-I915 builds.
- The `I915` preprocessor guard must match how this source subset is built; a mismatch would silently select stubs.

## Test/Build Signals

- Build should verify both declaration and stub paths if the source is used outside the normal i915 build.
- Runtime behavior is covered by `vlv_clock.c` when `I915` is enabled; stub path has no runtime hardware effect.
- No build or test command was run for this documentation-only research item.
