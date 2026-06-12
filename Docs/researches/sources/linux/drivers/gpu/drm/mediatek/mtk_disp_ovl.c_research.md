# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_disp_ovl.c

## Purpose

This file implements the MediaTek DISP_OVL overlay engine. It exposes a multi-layer compositor for DRM planes, handles format conversion, alpha and blend mode programming, rotation/reflection, AFBC metadata on supported SoCs, vblank interrupts, and platform/component registration.

## Important APIs/Data Structures

- `struct mtk_disp_ovl_data` captures hardware variants: address register layout, GMC field width, layer count, RGB565 encoding, SMI-ID behavior, AFBC support, blend modes, format list, and extended color-format register support.
- `struct mtk_disp_ovl` stores the clock, MMIO base, CMDQ metadata, vblank callback state, and matched hardware data.
- Public helpers include vblank registration/enabling, format/blend capability queries, `mtk_ovl_clk_enable`, `mtk_ovl_start`, `mtk_ovl_config`, layer count and rotation helpers, `mtk_ovl_layer_check`, `mtk_ovl_layer_config`, and background-color input toggles.
- Format tables distinguish older 8-bit formats from MT8195 formats that add 10-bit RGB variants.
- Register macros cover layer enable, ROI size/background, per-layer control/size/offset/pitch/address, RDMA GMC, AFBC datapath bits, and extended bit-depth fields.

## Control Flow

- Probe gets the IRQ, clock, MMIO, optional CMDQ client register, match data, requests the frame-complete interrupt, enables runtime PM, and registers the component.
- The IRQ handler clears `DISP_REG_OVL_INTSTA` and invokes the registered vblank callback when present.
- `mtk_ovl_config()` programs ROI size and opaque black background, then pulses reset.
- `mtk_ovl_layer_config()` turns a layer off when pending state is disabled. Otherwise it converts the DRM format and blend mode to hardware control bits, applies alpha behavior, adjusts the source address for reflection/180-degree rotation, toggles AFBC, writes pitch/size/offset/address registers, programs AFBC header metadata when needed, sets 8-bit versus 10-bit depth, and enables the layer.
- `mtk_ovl_layer_on()` sets per-layer RDMA and GMC thresholds before asserting the source-enable bit.

## Dependencies

- DRM blend, framebuffer, and FourCC definitions.
- Linux clock, component, platform, PM runtime, IRQ, OF, module, and CMDQ support.
- Mediatek local display plumbing from `mtk_crtc.h`, `mtk_ddp_comp.h`, `mtk_disp_drv.h`, and `mtk_drm_drv.h`.
- Plane state data from Mediatek plane code, especially `struct mtk_plane_state` and its pending state fields.

## Integration Points

- The DRM plane implementation queries OVL formats, layer count, rotations, blend modes, and AFBC support through this file's helpers.
- CRTC atomic commits call config and per-layer config helpers using CMDQ packets for synchronized register updates.
- Vblank delivery is integrated through callback registration and `OVL_FME_CPL_INT`.
- The top-level DRM driver registers the platform driver and includes OVL and OVL_2L component IDs in SoC path tables.

## Risks

- Format conversion is dense and SoC-specific; wrong `fmt_rgb565_is_0`, premultiplied blend support, byte swap, or RGB swap selection causes visible color or alpha errors.
- Address adjustment for reflection assumes pitch and dimensions are valid and can underflow if a malformed pending state reaches the driver.
- AFBC programming depends on modifier, header address, and pitch fields being correctly prepared upstream.
- The source contains visible duplicated statements in `mtk_ovl_get_blend_modes()` and duplicated comment text, which should be treated as build/readability signals for this snapshot.
- Vblank IRQ returns `IRQ_NONE` when no callback is registered after clearing status, which can complicate interrupt accounting if enabled early.

## Test/Build Signals

- Build should validate all compatible match-data initializers and both CMDQ paths.
- Plane tests should cover RGB565/RGB888/XRGB/ARGB/BGR/ABGR/YUYV/UYVY plus MT8195 10-bit formats.
- Atomic tests should exercise alpha modes, no-pixel-alpha formats, rotation 180, reflection X/Y, AFBC and linear modifiers, and disabled layers.
- Runtime validation should confirm frame-complete IRQ delivery and layer GMC programming under multi-layer composition.
