# Research: sources/linux/drivers/gpu/drm/exynos/regs-rotator.h

## Purpose
`regs-rotator.h` defines the Samsung Exynos rotator register layout and bitfields for configuration, image control, status, source/destination DMA addresses, buffer sizes, crop positions, and alignment helpers.

## Important APIs and Data Structures
- `ROT_CONFIG`, `ROT_CONTROL`, and `ROT_STATUS` describe IRQ enable, format, flip/rotation, start, and completion/error status.
- `ROT_SRC_BUF_ADDR(n)` and `ROT_DST_BUF_ADDR(n)` address source and destination plane DMA registers.
- `ROT_SET_BUF_SIZE_*`, `ROT_CROP_POS_*`, and `ROT_SRC_CROP_SIZE_*` pack geometry values.
- `ROT_ALIGN`, `ROT_MIN`, and `ROT_MAX` are helper macros for aligned size/limit calculations.

## Control Flow
The header has no runtime flow. The rotator driver writes these registers during IPP task commit and reads/clears `ROT_STATUS` in the IRQ handler.

## Dependencies
The file is consumed by `exynos_drm_rotator.c` and depends on the driver to perform MMIO access, validate formats, and serialize tasks.

## Integration Points
It is the hardware contract behind the Exynos DRM IPP rotator. IPP task source/destination buffers, crop rectangles, and transform flags map directly to these macros.

## Risks
Only two hardware format values are defined here, so driver-advertised formats must remain narrow. Status bits are encoded through an IRQ value field and pending-bit writeback; incorrect clearing could lose completion signals. Geometry macros do not mask values before shifting.

## Test and Build Signals
Compile usage through `exynos_drm_rotator.c`. Runtime signals include correct IRQ enable/clear, successful complete versus illegal status reporting, accurate DMA plane addressing, crop geometry, and rotation/flip output.
