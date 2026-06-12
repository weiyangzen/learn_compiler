# Research: sources/linux/drivers/gpu/drm/exynos/regs-gsc.h

## Purpose
`regs-gsc.h` defines MMIO offsets and bitfields for the Exynos G-Scaler block. It covers enable/reset/IRQ control, input and output formats, memory/local paths, crop and scaled sizes, prescaler/main scaler ratios, DMA base addresses, rotation, global alpha, and status.

## Important APIs and Data Structures
- Macro groups include `GSC_ENABLE`, `GSC_SW_RESET`, `GSC_IRQ`, `GSC_IN_CON`, `GSC_OUT_CON`, source/crop/scaled size registers, prescaler/scaler ratio registers, and plane base address registers.
- Format macros distinguish RGB, multiple YUV layouts, chroma order, tiled mode, stride behavior, and local versus memory path.
- Rotation macros encode 90/180/270 degree rotations and x/y flips in input control bits.

## Control Flow
No executable code is present. GSC driver code composes these macros to reset the block, program source/destination buffers and geometry, enable processing, and handle completion/error interrupts.

## Dependencies
The header depends on including driver code for register IO and validation. It is part of Exynos DRM/media image-processing support and pairs with code that understands DRM fourcc formats and IPP tasks.

## Integration Points
GSC is another Exynos image processor in the same family as FIMC, rotator, and scaler. These macros let an IPP-style driver translate task rectangles, scaling ratios, formats, and DMA addresses into hardware register writes.

## Risks
The macros expose many hardware modes that may not be valid in every combination. Typos preserved in names such as `OEDER` can make usage inconsistent. Packed width/height fields must respect hardware bit limits and alignment constraints outside the header.

## Test and Build Signals
Build users should compile without macro conflicts. Runtime validation should include RGB/YUV format conversion, tiled and linear paths, scaling limits, rotation/flip, memory/local path selection, IRQ frame-done handling, and reset recovery.
