# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_aal.c

## Purpose
This file implements the MediaTek DISP_AAL display block driver. It provides clock control, size configuration, optional gamma LUT programming, start/stop control, component framework registration, and platform matching for AAL hardware variants.

## Important APIs and Data Structures
`struct mtk_disp_aal` stores the block clock, MMIO registers, CMDQ register metadata, and platform data. `struct mtk_disp_aal_data` currently tracks whether the block supports gamma. Exported functions used by DDP callbacks are `mtk_aal_clk_enable()`, `mtk_aal_clk_disable()`, `mtk_aal_config()`, `mtk_aal_gamma_get_lut_size()`, `mtk_aal_gamma_set()`, `mtk_aal_start()`, and `mtk_aal_stop()`.

## Control Flow
Probe allocates state, gets the clock, maps registers, optionally gets CMDQ client register info, stores match data, sets driver data, and adds the component. Config writes input and output size registers through `mtk_ddp_write()`. Gamma setup exits if unsupported or absent, converts DRM LUT entries to 10-bit hardware values, writes 512 LUT words directly, enables the gamma LUT, and disables relay mode. Start writes `AAL_EN`; stop clears it.

## Dependencies
The driver depends on clocks, component framework, OF/platform matching, CMDQ metadata, DRM color LUT helpers through included CRTC headers, and DDP write helpers from `mtk_ddp_comp.h`.

## Integration Points
`mtk_ddp_comp.c` maps AAL components to the `ddp_aal` callback table, and `mtk_crtc.c` invokes those callbacks during path config/start/stop and color-management flush. The main MediaTek DRM driver registers the platform driver elsewhere in the folder.

## Risks
Gamma programming uses direct `writel()` rather than CMDQ packet writes, so updates may not be synchronized the same way as size/config writes. Only MT8173 match data enables gamma; other compatibles return LUT size zero. LUT size is fixed at 512 entries and must match DRM color-management setup.

## Test and Build Signals
Build signals require `mediatek-drm` object linkage. Runtime signals include component probe, AAL clock enable, correct size writes during modeset, gamma property exposure on MT8173, visible gamma changes, and clean start/stop on CRTC enable/disable.
