# Research: sources/linux/drivers/gpu/drm/i915/intel_clock_gating.h

## Purpose
This header declares the public clock-gating initialization entry points used by the i915 driver.

## Important APIs/Data Structures
- Forward declaration of `struct drm_device`.
- `intel_clock_gating_hooks_init(struct drm_device *drm)` selects the platform callback table.
- `intel_clock_gating_init(struct drm_device *drm)` executes the selected callback.

## Control Flow
The intended flow is two-stage: initialize hooks once platform detection is available, then invoke clock-gating programming at the appropriate hardware initialization point.

## Dependencies
- The implementation depends on i915 private state behind the generic `drm_device`.
- Consumers only need this header and do not need register definitions.

## Integration Points
- Included by driver initialization code that coordinates hardware setup.
- Implementation stores the selected function table in `drm_i915_private`.

## Risks
- Calling `intel_clock_gating_init()` before hooks are initialized would dereference an unset platform callback.
- The header intentionally hides platform-specific details, so misuse is mostly ordering-related.

## Test/Build Signals
- Build coverage confirms the two declared symbols match the implementation.
- Runtime debug output in the implementation signals no-op fallback selection.
