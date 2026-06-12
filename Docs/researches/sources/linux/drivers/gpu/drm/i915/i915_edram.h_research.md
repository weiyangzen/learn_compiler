# Research: sources/linux/drivers/gpu/drm/i915/i915_edram.h

## Purpose
This header declares the eDRAM detection entry point used during hardware probe.

## Important APIs/Data Structures
- `void i915_edram_detect(struct drm_i915_private *i915)` reads hardware capability state and fills `i915->edram_size_mb`.
- `struct drm_i915_private` is forward declared.

## Control Flow
No control flow is implemented here. The call belongs in the hardware-probe sequence after MMIO setup and before feature users depend on the eDRAM size.

## Dependencies
The header has no heavy includes and only requires a forward declaration for the private device structure.

## Integration Points
`i915_driver.c` includes this header and calls `i915_edram_detect()` in `i915_driver_hw_probe()`. `i915_drv.h` later exposes `HAS_EDRAM()` and `HAS_WT()` based on the populated field.

## Risks
The include guard name is `__I915_DRAM_H__`, which is slightly broader than the filename but functional. Moving or omitting the detection call can leave `HAS_EDRAM()` false on capable platforms.

## Test/Build Signals
Compilation catches declaration/definition drift. Runtime validation requires supported eDRAM hardware to report a nonzero `edram_size_mb`.
