# Research: sources/linux/drivers/gpu/drm/exynos/regs-scaler.h

## Purpose
`regs-scaler.h` defines the Samsung Exynos scaler register map and bitfields for source/destination images, ratios, rotation, scaling coefficients, color-space conversion, blending, fill, queueing, CRC, interrupts, status, timeout, and shadow registers.

## Important APIs and Data Structures
- Register offset groups cover global status/config, interrupts, source and destination planes, ratios, rotation, coefficient tables, CSC coefficients, dither/version/cycle counters, blend/fill, command queue, CRC, and shadow offset.
- `SCALER_GET()` and `SCALER_SET()` pack and extract bitfields.
- Format constants such as `SCALER_YUV420_2P_UV`, `SCALER_RGB_565`, `SCALER_ARGB8888`, and YUV422 variants match the driver's DRM format table.
- Interrupt enable/status macros distinguish frame-end from timeout and illegal source/destination conditions.

## Control Flow
The header contains no executable code. `exynos_drm_scaler.c` uses the macros to reset the block, program source and destination DMA/format/geometry, write ratios and rotation, load CSC coefficients, enable interrupts, and start hardware.

## Dependencies
The scaler driver supplies MMIO access, format validation, and task serialization. Some register groups are marked as not shadowed, which affects how callers should time writes relative to command start.

## Integration Points
The macros are the hardware layer for the Exynos DRM IPP scaler. DRM fourcc values, IPP rectangles, scaling ratios, tiled modifiers, and transform flags are converted into these register fields.

## Risks
Field macros depend on valid bit ranges and caller-side bounds. Illegal-condition interrupt bits are numerous, but the current driver reports them generically. Coefficient registers are defined but not loaded by the current commit path, so default hardware coefficients may matter for quality.

## Test and Build Signals
Compile through the scaler driver. Runtime signals include frame-end interrupts, timeout/illegal interrupt handling, RGB/YUV format conversion, tiled input handling, correct ratios for rotated versus non-rotated tasks, CSC output, and reset/start behavior.
