# Research: sources/linux/include/drm/intel/intel_gmd_interrupt_regs.h

## Purpose
Collects Intel graphics/display interrupt register offsets and bit definitions for legacy i915, Gen8, Gen11, and Valleyview-style interrupt routing.

## Important APIs/Data Structures
Defines interrupt bit masks such as `I915_PM_INTERRUPT`, pipe vblank/event bits, `GEN8_MASTER_IRQ`, `GEN8_DE_*`, `GEN11_GFX_MSTR_IRQ`, `GEN11_GU_MISC_*`, and Valleyview IIR/IER/IMR/ISR register offsets.

## Control Flow
No executable flow exists here. Interrupt setup code composes masks, writes enable/mask registers, reads status/identity registers, and dispatches to display, GT, PCU, or misc handlers based on these bits.

## Dependencies
Depends on MMIO and bit helper macros supplied by including code, including `_MMIO`, `I915_IRQ_REGS`, and platform base constants.

## Integration Points
Integrates interrupt handling code with hardware register layout. It is shared vocabulary for display pipe events, GT user interrupts, power-management events, and misc/GSC-related interrupt lines.

## Risks
Several bit positions are reused with generation-specific meanings. Using a mask on the wrong platform can lose interrupts or acknowledge unrelated sources.

## Test/Build Signals
Build signals are macro availability from register helper headers. Runtime signals include correct vblank/event delivery, stable interrupt enable/mask behavior, and no stuck IIR bits after acknowledgement.
