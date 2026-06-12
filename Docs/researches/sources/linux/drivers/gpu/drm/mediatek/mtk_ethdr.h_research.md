# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_ethdr.h

## Purpose
Declares the external ETHDR display component API used by the MediaTek DRM pipeline.

## Important APIs/Data Structures
The header exposes lifecycle helpers `mtk_ethdr_start()`, `mtk_ethdr_stop()`, `mtk_ethdr_clk_enable()`, and `mtk_ethdr_clk_disable()`. It declares display setup through `mtk_ethdr_config()`, per-layer setup through `mtk_ethdr_layer_config()`, blend capability lookup through `mtk_ethdr_get_blend_modes()`, and vblank callback registration/unregistration/enabling.

## Control Flow
The header has no executable flow. It defines the call contract that higher-level display code follows: enable clocks, configure the ETHDR block for a mode, configure individual layers from `mtk_plane_state`, start output, and optionally register vblank notification.

## Dependencies
The prototypes depend on `struct device`, `struct cmdq_pkt`, and `struct mtk_plane_state`. Those types are supplied by Linux device infrastructure, MediaTek CMDQ, and the MediaTek plane helper.

## Integration Points
It is the integration surface between the ETHDR implementation and MediaTek CRTC/DDP users. The plane state dependency ties it directly to atomic plane updates.

## Risks
Because only declarations are present, callers must match the implementation's assumptions about valid layer indices, clock state, and CMDQ packet lifetime. Missing forward declarations in a translation unit can require include ordering through other MediaTek DRM headers.

## Test/Build Signals
Build success checks that all users include the right dependent type definitions and link against `mtk_ethdr.c`. Runtime signal comes from callers successfully configuring and starting the ETHDR component through this API.
