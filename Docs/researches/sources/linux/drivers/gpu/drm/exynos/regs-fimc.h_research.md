# Research: sources/linux/drivers/gpu/drm/exynos/regs-fimc.h

## Purpose
`regs-fimc.h` defines register offsets and bitfields for the Exynos FIMC image-processing block. The register set covers input/output DMA buffers, cropping, scaling, capture, image effects, color formats, rotation/flip, local paths, and interrupt/status handling.

## Important APIs and Data Structures
- This is a macro-only hardware register header.
- `EXYNOS_CI*`, `EXYNOS_CIO*`, and `EXYNOS_CII*` macros define source/output/capture buffer addresses, offsets, formats, scaler ratios, status, and sequencing registers.
- Field macros cover source and target width/height, crop offsets, DMA burst/sequence behavior, format selections, rotation/flip, RGB/YUV ordering, scaler ratios, and frame-end/overflow status.

## Control Flow
The header has no runtime control flow. FIMC driver code uses these constants to program memory-to-memory or capture operations, set source and destination geometry, configure the scaler, start/stop processing, and decode interrupt status.

## Dependencies
The file depends only on C preprocessor use by FIMC-related drivers. It represents Samsung hardware register definitions and is not tied to the DRM plane helpers directly, although it is part of the Exynos DRM image-processing ecosystem.

## Integration Points
FIMC code can use these macros in the same broad IPP pipeline as rotator/scaler/GSC blocks: framebuffer DMA addresses and rectangles are translated into hardware registers, then completion status is signaled through interrupts.

## Risks
The header is large and encodes many packed bitfields without type or range checking. Some format and path choices are mutually exclusive in hardware but not enforced by macros. Buffer address arrays and sequence registers must match the number of frames/planes expected by the active operation.

## Test and Build Signals
Compile-time signal is successful inclusion by FIMC users. Runtime signals are correct FIMC crop/scale/rotate output, no DMA address faults, expected frame-end interrupts, and accurate handling of overflow/status bits.
