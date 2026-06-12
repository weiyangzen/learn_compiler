# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_ccorr.c

## Purpose
This file implements the MediaTek DISP_CCORR color-correction display block. It supports clock control, size and engine configuration, start/stop, DRM CTM programming, component framework binding, and SoC-specific matrix precision.

## Important APIs and Data Structures
`struct mtk_disp_ccorr` stores clock, MMIO base, CMDQ register metadata, and `struct mtk_disp_ccorr_data`. Platform data supplies `matrix_bits`, with MT8183 using 10-bit and MT8192 using 11-bit matrix coefficients. DDP callback functions are `mtk_ccorr_clk_enable()`, `mtk_ccorr_clk_disable()`, `mtk_ccorr_config()`, `mtk_ccorr_start()`, `mtk_ccorr_stop()`, and `mtk_ccorr_ctm_set()`.

## Control Flow
Probe allocates state, acquires clock and MMIO, optionally gets CMDQ metadata, stores match data, and registers as a component. Config writes output size and enables the CCORR engine through `mtk_ddp_write()`. `mtk_ccorr_ctm_set()` returns if no CTM blob is present, converts the 3x3 DRM S31.32 matrix to fixed-point coefficients using the platform bit width, and writes five coefficient registers. Start sets `CCORR_EN`; stop clears it.

## Dependencies
The implementation depends on component and platform driver APIs, clocks, CMDQ, DRM CTM/color helpers via CRTC includes, and the common DDP write helpers.

## Integration Points
`mtk_ddp_comp.c` exposes CCORR through the `ddp_ccorr` function table. `mtk_crtc_atomic_flush()` calls `mtk_ddp_ctm_set()` for all components when color management changes, reaching this driver when the path includes CCORR.

## Risks
`mtk_ccorr_ctm_set()` dereferences `ccorr->data` for `matrix_bits`; every compatible used with this driver must provide match data. CTM writes currently use a NULL CMDQ packet, forcing direct MMIO even when the rest of an atomic update uses CMDQ. Coefficient packing must match hardware signed/fixed-point expectations.

## Test and Build Signals
Runtime signals include successful component probe on MT8183/MT8192 compatibles, CRTC CTM property availability when CCORR is present, visible color transform changes, and no register write faults during atomic color updates.
