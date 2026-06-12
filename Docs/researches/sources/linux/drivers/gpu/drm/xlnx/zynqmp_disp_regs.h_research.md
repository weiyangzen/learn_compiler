# Research: sources/linux/drivers/gpu/drm/xlnx/zynqmp_disp_regs.h

## Purpose
Provides register offsets, bit fields, masks, and constants for the ZynqMP display controller's blender, AV buffer manager, live input, palette, and audio blocks.

## Important APIs/Data Structures
The file is macro-only. Important groups include `ZYNQMP_DISP_V_BLEND_*` blender controls, `ZYNQMP_DISP_AV_BUF_*` buffer/channel/format controls, scaling factor constants, live format controls, and `ZYNQMP_DISP_AUD_*` audio mixer/status/reset registers.

## Control Flow
There is no control flow. The display and audio source files use these macros to compose MMIO writes and masks.

## Dependencies
The header depends on `<linux/bits.h>` for `BIT()` and `GENMASK()` style bit definitions.

## Integration Points
`zynqmp_disp.c` consumes the blender and AV buffer definitions. `zynqmp_dp_audio.c` consumes the audio register definitions through the display register map.

## Risks
Incorrect offsets or masks would directly corrupt hardware programming. Because macros are low-level constants, callers must also ensure write ordering and matching format/scaling-factor selection.

## Test/Build Signals
Build validates macro names and syntax. Runtime validation is hardware oriented: correct video format, blending, DMA output, and audio behavior indicate that register constants match the IP block.
