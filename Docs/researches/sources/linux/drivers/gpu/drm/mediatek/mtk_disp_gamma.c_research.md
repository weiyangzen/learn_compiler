# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_gamma.c

## Purpose

This file implements the MediaTek DISP_GAMMA display pipeline component. It programs gamma lookup tables, configures the gamma block frame size and optional dithering, manages the block clock, and registers a platform/component driver so the top-level Mediatek DRM driver can bind it into a CRTC path.

## Important APIs/Data Structures

- `struct mtk_disp_gamma_data` describes SoC-specific LUT behavior: dithering support, differential LUT encoding, bank size, total LUT size, and LUT bit depth.
- `struct mtk_disp_gamma` stores the block clock, MMIO base, optional CMDQ client register metadata, and the matched SoC data.
- Exported component helpers include `mtk_gamma_clk_enable`, `mtk_gamma_clk_disable`, `mtk_gamma_get_lut_size`, `mtk_gamma_set`, `mtk_gamma_config`, `mtk_gamma_start`, and `mtk_gamma_stop`.
- Register definitions cover the enable bit, relay/LUT/dither configuration, frame size, LUT bank selector, and 10-bit versus 12-bit LUT packing.
- Match data is provided for `mt8173`, `mt8183`, and `mt8195` gamma blocks.

## Control Flow

- Probe allocates `struct mtk_disp_gamma`, gets the clock, maps MMIO, optionally resolves CMDQ register metadata, stores `of_device_get_match_data()`, and calls `component_add()`.
- `mtk_gamma_config()` writes the output size using CMDQ-aware `mtk_ddp_write()` and delegates dither setup to `mtk_dither_set_common()` when the SoC supports gamma dithering.
- `mtk_gamma_set()` exits early when the CRTC state has no gamma LUT. Otherwise it walks one or more LUT banks, extracts DRM LUT entries to the hardware bit width, optionally writes odd entries as differences, and writes the packed values to `DISP_GAMMA_LUT` and, for 12-bit mode, `DISP_GAMMA_LUT1`.
- After programming LUT memory, `mtk_gamma_set()` updates the gamma config register to enable LUT processing, disable relay mode, and set the rising/descending LUT type on non-dither hardware.
- Start and stop directly toggle `DISP_GAMMA_EN`; remove unregisters the component.

## Dependencies

- Linux platform, clock, component, OF, module, and CMDQ support.
- DRM color management types and helpers through `struct drm_crtc_state`, `struct drm_color_lut`, and `drm_color_lut_extract()`.
- Mediatek local interfaces from `mtk_crtc.h`, `mtk_ddp_comp.h`, `mtk_disp_drv.h`, and `mtk_drm_drv.h`.
- The common DDP write helpers provide optional command-queue programming for atomic pipeline updates.

## Integration Points

- The top-level Mediatek DRM module registers `mtk_disp_gamma_driver` and includes gamma component IDs in several SoC display paths.
- CRTC color-management code calls `mtk_gamma_get_lut_size()` to size the DRM gamma property and `mtk_gamma_set()` to commit LUT contents.
- `mtk_gamma_config()` is invoked as part of pipeline mode programming and shares dithering behavior with other DISP components.
- Device tree compatible strings select the hardware LUT layout and bank behavior.

## Risks

- LUT programming depends on exact hardware packing. A wrong `lut_bits`, `lut_bank_size`, or `lut_diff` value will produce incorrect color output without necessarily failing probe.
- Differential LUT mode subtracts adjacent DRM entries; non-monotonic or descending tables can expose underflow-like behavior because the subtraction is performed before extraction.
- `mtk_gamma_lut_is_descending()` is called with `lut_size - 1` in this source, so its last-entry calculation intentionally or accidentally ignores the final programmed LUT element.
- The visible source contains a duplicated `if (gamma->data && gamma->data->has_dither)` line in `mtk_gamma_config()`, which is a build/readability warning even though it may still parse as nested single-line `if` statements.
- Clock enable/disable are thin wrappers and rely on callers to sequence power and MMIO access correctly.

## Test/Build Signals

- Build should compile `mtk_disp_gamma.c` with CMDQ both reachable and not reachable, since the CMDQ register lookup is conditional.
- A DRM atomic commit with a non-null gamma LUT should write LUT memory and clear relay mode; a commit without gamma LUT should leave the block unchanged.
- SoC-specific smoke tests should cover 10-bit single-bank LUTs, 10-bit differential LUTs, and 12-bit multi-bank LUTs.
- Mode-setting tests should verify size programming and dithering behavior through visible output or register inspection.
