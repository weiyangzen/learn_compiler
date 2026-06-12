# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_merge.c

## Purpose

This file implements the MediaTek DISP_MERGE component. The block can act as a buffering stage or merge left/right input streams into one output stream, with optional FIFO threshold programming, mute support, an async clock, and reset handling for some SoCs.

## Important APIs/Data Structures

- `struct mtk_disp_merge` holds MMIO registers, core and async clocks, CMDQ register metadata, FIFO and mute feature flags, and an optional reset control.
- Public helpers include `mtk_merge_start`, `mtk_merge_stop`, `mtk_merge_start_cmdq`, `mtk_merge_stop_cmdq`, `mtk_merge_config`, `mtk_merge_advance_config`, `mtk_merge_clk_enable`, `mtk_merge_clk_disable`, and `mtk_merge_mode_valid`.
- Register fields define merge enable, input/output size registers, swap mode, merge/buffer mode selection, SRAM buffer sizes, ultra/pre-ultra FIFO thresholds, and mute control.
- Device tree properties `mediatek,merge-fifo-en` and `mediatek,merge-mute` enable optional behaviors.

## Control Flow

- Probe allocates the private structure, maps MMIO, obtains the main clock, optionally obtains the `merge_async` clock and reset control, resolves CMDQ metadata, reads feature booleans from device tree, and registers as a component.
- Start clears mute if supported and writes `DISP_REG_MERGE_CTRL`; stop sets mute if supported, disables the block, and performs a reset when called without CMDQ and an async clock exists.
- `mtk_merge_config()` is a simple one-input wrapper around `mtk_merge_advance_config()`.
- `mtk_merge_advance_config()` validates non-zero height and left width, selects buffer, FIFO, or two-input merge mode, programs input/output dimensions, configures SRAM dimensions, and writes swap and mode fields.
- `mtk_merge_mode_valid()` rejects modes over the merge clock rate and applies an additional VBP-sensitive prefetch bandwidth heuristic.

## Dependencies

- Linux clock, component, OF, platform, reset, and CMDQ support.
- DRM mode types for `enum drm_mode_status` and `struct drm_display_mode`.
- Mediatek DDP helper writes from `mtk_ddp_comp.h` and display component declarations from `mtk_disp_drv.h`.

## Integration Points

- The top-level Mediatek DRM driver registers `mtk_disp_merge_driver` and uses merge component IDs in MT8195-era display paths.
- OVL adaptor code calls the CMDQ start/stop and advanced config helpers to configure merge blocks per layer.
- Mode validation can be surfaced through bridge/component validation when the merge block is in a display path.
- The optional reset control is tied to async-clock hardware variants and affects non-CMDQ stop sequencing.

## Risks

- The prefetch validation heuristic is hardware-experience based; unusual timings with small vertical back porch may be rejected even if the pixel clock is otherwise legal.
- `mtk_merge_clk_enable()` unconditionally calls `clk_prepare_enable(priv->async_clk)`. The clock is obtained with `devm_clk_get_optional()`, so callers rely on common clock behavior for optional NULL clocks.
- Reset is only issued for non-CMDQ stops when `async_clk` exists, so stop behavior differs between command-queue and direct paths.
- Invalid dimensions are logged and ignored rather than returned to the caller, so an upstream mode path may continue after a no-op config.

## Test/Build Signals

- Build should cover `CONFIG_MTK_CMDQ` reachable and unreachable cases.
- Functional tests should exercise one-input buffer mode, FIFO-enabled two-input/two-output buffer mode, and left/right merge mode with non-zero `r_w`.
- Register inspection after stop should confirm mute and reset behavior on hardware with `merge_async`.
- Mode validation tests should include standard 4K60 and high-refresh timings with small VBP to confirm the bandwidth heuristic.
