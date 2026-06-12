# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_ethdr.c

## Purpose
Implements the MediaTek ETHDR display block, including HDR front/back-end bypass setup, mixer ROI/layer configuration, vblank IRQ dispatch, clock handling, reset, and component registration.

## Important APIs/Data Structures
`enum mtk_ethdr_comp_id` names the mixer, VDO/GFX front ends, VDO back end, and ADL DS subblocks. `struct mtk_ethdr_comp` stores each subblock device, MMIO base, and CMDQ client register. `struct mtk_ethdr` stores all subblocks, 13 clocks, MMSYS device, vblank callback, IRQ, and reset control. Exported helpers include `mtk_ethdr_config()`, `mtk_ethdr_layer_config()`, clock start/stop, blend mode query, and vblank callback control.

## Control Flow
Probe maps each child register range with `of_iomap()`, optionally acquires CMDQ bases, gets optional clocks, requests the mixer IRQ, obtains reset controls, and adds the component. Bind stores the MMSYS device passed by the master. Configuration bypasses HDR processing blocks, sets mixer ROI/background/datapath defaults, and delegates routing details to MMSYS helpers. Per-layer config validates layer index and pending state, computes aligned width and odd-X handling, writes size/offset/alpha registers, and enables the source bit.

## Dependencies
Uses component framework, clk bulk APIs, reset controls, MediaTek CMDQ, MMSYS mixer/HDR helpers, DRM blend constants, and `mtk_plane_state`.

## Integration Points
Called by MediaTek CRTC/DDP code as a display component. Layer programming consumes pending plane state created by `mtk_plane.c`. MMSYS integration controls routing/channel swap around the ETHDR mixer.

## Risks
Layer widths are aligned down to even pixels, so odd or very small widths can become invalid. The code intentionally uses size zero instead of source disable to avoid hardware shift, which is a hardware-specific behavior. IRQs return `IRQ_NONE` without a vblank callback.

## Test/Build Signals
Build requires MediaTek DRM display helpers and optional CMDQ. Runtime validation includes clocks enabling, component bind, correct mixer ROI, vblank callback firing on IRQ, and blend modes matching plane properties.
