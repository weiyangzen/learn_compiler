# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-reg.h

## Purpose
This header defines the Samsung FIMC register map, bit masks, field encoders, SYSREG offsets, and hardware helper prototypes. It is the shared contract for programming the FIMC camera/scaler/DMA block.

## Important APIs/Data Structures
The file defines registers for source format, window offsets, global control, DMA plane addresses, target format, output control, scaler, status, image capture, image effects, input DMA, original sizes, tile parameters, CSI image format, buffer sequence masks, and SYSREG writeback fields. It declares all exported `fimc_hw_*` helpers and provides inline `fimc_hw_set_dma_seq()`.

## Control Flow
There is no direct runtime flow, but the definitions support the programming sequence in `fimc-reg.c`: reset, configure camera or DMA input, configure scaler and target, set addresses and sequence masks, enable capture, and handle interrupts or frame indices.

## Dependencies
It includes `linux/bitops.h` and `fimc-core.h`, which supplies `struct fimc_dev`, `struct fimc_ctx`, `struct fimc_addr`, `struct fimc_source_info`, and frame metadata types.

## Integration Points
The header is used by FIMC M2M, capture, and media-device integration code. Register constants such as `FIMC_REG_CSIIMGFMT_*` connect camera input programming to MIPI-CSIS media-bus formats.

## Risks
Field masks encode hardware widths directly, so validation in caller layers must keep dimensions inside range. Some macros use simple shifts without masking arguments. SYSREG bits are SoC-specific and must match variants that actually support ISP writeback.

## Test/Build Signals
Build coverage across Exynos variants is important because register availability and feature bits differ. Runtime signals include correct DMA sequence masks, frame index reads, capture status bits, and no regressions in M2M or camera capture setup.
