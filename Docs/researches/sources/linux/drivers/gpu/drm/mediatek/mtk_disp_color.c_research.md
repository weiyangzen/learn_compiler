# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_color.c

## Purpose
This file implements the MediaTek DISP_COLOR block driver. It provides clock control, mode size programming, start/bypass setup, component registration, and SoC-specific register-offset handling for several MediaTek display color blocks.

## Important APIs and Data Structures
`struct mtk_disp_color` stores an optional associated CRTC pointer, block clock, MMIO base, CMDQ register metadata, and platform data. `struct mtk_disp_color_data` supplies `color_offset`, used by macros to compute the start, width, and height registers. Exported DDP callback functions are `mtk_color_clk_enable()`, `mtk_color_clk_disable()`, `mtk_color_config()`, and `mtk_color_start()`.

## Control Flow
Probe allocates private state, gets the clock, maps MMIO, optionally obtains CMDQ metadata, stores match data, sets driver data, and adds the component. Config writes width and height through `mtk_ddp_write()` to SoC-offset registers. Start writes `COLOR_BYPASS_ALL | COLOR_SEQ_SEL` to the main config register and enables the block at the SoC-specific start offset.

## Dependencies
The driver depends on clocks, component framework, OF/platform matching, optional CMDQ metadata, and common DDP write helpers. It is compiled as part of the MediaTek DRM core object.

## Integration Points
`mtk_ddp_comp.c` maps COLOR components to `ddp_color`, and `mtk_crtc.c` calls config/start/clock callbacks while enabling a DDP path. Match data covers `mediatek,mt2701-disp-color`, `mediatek,mt8167-disp-color`, and `mediatek,mt8173-disp-color`.

## Risks
The file declares `mtk_color_bypass_shadow()` in the shared header but this source subset does not implement it here, so that symbol must be provided elsewhere or be unused in this build context. Start unconditionally enables bypass-all behavior, so functional color processing is not configured by this driver. Wrong `color_offset` data would write width/height/start to invalid registers.

## Test and Build Signals
Build signals include successful linkage of `mediatek-drm`. Runtime signals include component probe for supported compatibles, clock enable, correct size programming on modeset, and display output continuing through the COLOR block after `mtk_color_start()`.
