# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.h

## Purpose
This header defines the FIMC-LITE register map, bit fields, and low-level hardware helper prototypes. It is the contract between the FIMC-LITE driver logic and the MMIO programming layer.

## Important APIs/Data Structures
It defines offsets such as `FLITE_REG_CISRCSIZE`, `FLITE_REG_CIGCTRL`, `FLITE_REG_CIIMGCPT`, DMA address registers, status registers, and the buffer sequence register. Important bit groups cover input format selection, interrupt masks, software reset, test pattern, MIPI selection, output DMA format, overflow/status bits, and camera port selection. The inline `flite_hw_set_dma_buf_mask()` writes the DMA sequence mask directly.

## Control Flow
The header has no standalone control flow, but its declarations support the flow in `fimc-lite.c`: reset, program bus and format, configure DMA, enable interrupts, start capture, handle IRQ status, and mask completed DMA buffers.

## Dependencies
It includes `linux/bitops.h` and `fimc-lite.h`, so the helper declarations can refer to `struct fimc_lite`, `struct flite_frame`, and `struct flite_buffer`.

## Integration Points
All exported functions are implemented in `fimc-lite-reg.c` and consumed by `fimc-lite.c`. The register constants must match the FIMC-LITE hardware documentation and are used under the driver's spinlock in streaming and interrupt paths.

## Risks
Duplicate bit value use in `FLITE_REG_CIWDOFST_WINOFSEN` and `FLITE_REG_CIWDOFST_CLROVIY` reflects hardware semantics but can be confusing during maintenance. Register masks encode field sizes directly; wrong frame limits in higher layers could still overflow fields if validation regresses.

## Test/Build Signals
Compilation catches missing helper implementations and structure declaration drift. Hardware smoke tests should inspect debug register dumps and verify interrupts, crop offsets, and buffer sequence masks match expected stream configuration.
