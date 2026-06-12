# Research: sources/linux/drivers/gpu/drm/arm/malidp_regs.h

## Purpose
Defines Mali-DP register offsets, interrupt bit masks, config-valid bits, timing macros, scaling-engine registers, memory-write registers, DP500/DP550/DP650 address maps, MMU control bits, AFBC decoder bits, and register-layout notes.

## Important APIs/Data Structures
- DE/SE/DC interrupt definitions for DP500, DP550, and DP650.
- Common bits such as `MALIDP_CFG_VALID`, `MALIDP_DISP_FUNC_GAMMA`, `MALIDP_DISP_FUNC_CADJ`, and `MALIDP_SE_MEMWRITE_EN`.
- Timing construction macros for porch, sync width, and active size fields.
- Scaling engine and coefficient-table offsets/macros.
- Memory-write offsets like `MALIDP_MW_FORMAT`, strides, and pointer registers.
- Variant base addresses and MMU/AFBC control bits.

## Control Flow
This file contains no executable logic. Its constants drive all register access in the hardware, CRTC, plane, writeback, and IRQ code.

## Dependencies
- Consumed by `malidp_hw.h` and implementation files through hardware MMIO helpers.
- Encodes SoC/IP documentation for DP500, DP550, and DP650 register layouts.

## Integration Points
- Variant maps in `malidp_hw.c` refer to the base offsets and feature-specific bits.
- Plane code uses layer, MMU, and AFBC offsets.
- Writeback code uses memory-write register offsets.
- IRQ setup and handlers depend on the interrupt bit definitions.

## Risks
- Wrong variant-specific offsets can corrupt unrelated hardware registers.
- Interrupt bit naming differs between variants; using the wrong map can miss vblank or error handling.
- The header notes DP500’s nonstandard layout, making variant mapping mandatory.

## Test/Build Signals
- Build catches missing constants but not semantic register mistakes.
- Runtime signals include successful modeset, scaling, writeback, MMU prefetch, AFBC scanout, and IRQ behavior across all supported variants.
