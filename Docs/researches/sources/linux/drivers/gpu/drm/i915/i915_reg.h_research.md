# Research: sources/linux/drivers/gpu/drm/i915/i915_reg.h

## Purpose
`i915_reg.h` is the central i915 MMIO register definition header for the non-display portions represented in this subset. It documents the local register macro style and defines offsets, bit masks, field helpers, and register groups for GPU reset, stolen memory, IOSF sideband access, fence registers, ring bases, HECI/GSC, GT/PM interrupts, clock gating, L3 parity, power/frequency registers, GGTT sizing, and platform-specific workarounds.

## Important APIs/data structures
The file exports preprocessor definitions rather than functions. Important macros include `_MMIO()`-wrapped `i915_reg_t` constants such as `GU_CNTL`, `DEBUG_RESET_I830`, `PGTBL_CTL`, `GEN8_GT_ISR(which)`, `GEN7_L3CDERRST1(slice)`, and many ring base constants. It also defines grouped helper values through `I915_IRQ_REGS()` and `I915_ERROR_REGS()` from `i915_reg_defs.h`.

## Control flow
There is no runtime control flow. Compile-time macro expansion selects register offsets and bit values. Function-like macros encode platform variation, indexed register instances, and bit-field extraction/preparation.

## Dependencies
It depends on `i915_reg_defs.h` for typed MMIO wrappers and on `display/intel_display_reg_defs.h` for display base constants such as `VLV_DISPLAY_BASE`. It also relies on DRM bit helper macros from the included definitions.

## Integration points
This header is consumed by uncore MMIO readers/writers, interrupt setup, GT initialization, stolen memory handling, sysfs L3 parity code, utility code, and platform workaround code.

## Risks
Wrong offsets or bit masks can cause hardware hangs, invalid interrupt masking, broken power management, or memory corruption. The style guide warns against mass rewrites because register naming and platform-specific compatibility matter.

## Test/build signals
Build validation catches missing macro dependencies and type mismatches for `_MMIO()` users. Runtime signal comes from platform boot, interrupt handling, L3 parity sysfs, GT reset, and selftests that exercise register programming paths.
