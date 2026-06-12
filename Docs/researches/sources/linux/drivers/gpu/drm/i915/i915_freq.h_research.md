# Research: sources/linux/drivers/gpu/drm/i915/i915_freq.h

## Purpose
This header declares legacy frequency decode helpers for i9xx and Ironlake-era platforms.

## Important APIs/Data Structures
- `i9xx_fsb_freq(struct drm_i915_private *i915)`
- `ilk_fsb_freq(struct drm_i915_private *i915)`
- `ilk_mem_freq(struct drm_i915_private *i915)`

## Control Flow
No control flow is implemented here. Callers invoke the helpers after the relevant register access path is available.

## Dependencies
Only `struct drm_i915_private` is forward declared, keeping this header lightweight.

## Integration Points
Display and memory-latency code can include this header to query decoded FSB or memory frequencies without depending on the implementation file.

## Risks
The helpers are platform-specific; callers must not use them as generic frequency APIs on newer hardware. Incorrect call ordering before MMIO/MCHBAR setup can make register reads invalid.

## Test/Build Signals
Compilation catches signature drift. Runtime validation is through older-platform display/memory setup and debug logs from unknown strap values.
