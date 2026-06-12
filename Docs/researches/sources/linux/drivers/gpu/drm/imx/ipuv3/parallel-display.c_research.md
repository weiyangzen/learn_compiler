# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/parallel-display.c

## Purpose
`parallel-display.c` implements the i.MX IPUv3 parallel/DPI display bridge. It negotiates media bus formats with downstream panels/bridges, creates a simple encoder and bridge connector, and propagates bus flags/format to IPU CRTC state.

## Important APIs/Data Structures
`struct imx_parallel_display` stores device, optional fixed bus format, downstream bridge, and an embedded DRM bridge. `struct imx_parallel_display_encoder` embeds the DRM encoder. Important callbacks include bus-format negotiation helpers, `imx_pd_bridge_atomic_check()`, `imx_pd_bridge_attach()`, `imx_pd_bind()`, `imx_pd_probe()`, and `imx_pd_remove()`.

## Control Flow
Probe allocates the bridge, finds the downstream bridge from output port 1 or creates a legacy DPI bridge, parses the legacy `interface-pix-fmt` property into a media bus format, registers the DRM bridge, and adds the component. Bind allocates a plain encoder, parses possible CRTCs, attaches the local bridge without a connector, creates a bridge connector, and attaches it. During atomic format negotiation, output formats come from fixed DT format, downstream display info, or the full supported list; input formats validate and may prefer the legacy DT format over the panel format. Atomic check copies downstream bus flags to both bridge input/output state and to `imx_crtc_state`, sets bus format, and fixes DI sync pins to 2/3.

## Dependencies
The file depends on DRM bridge, bridge connector, OF helpers, `drm/bridge/imx.h` for legacy bridge support, media bus format constants, and `imx_drm_encoder_parse_of()`/`imx_crtc_state` from local IPUv3 DRM.

## Integration Points
It is an optional component under `DRM_IMX_PARALLEL_DISPLAY`. Its bridge sits between the IPU encoder and a downstream panel/bridge. Bus flags and input format are consumed by `ipuv3-crtc.c` when programming the DI signal configuration.

## Risks
Legacy `interface-pix-fmt` can intentionally override panel bus format to support hardware swizzling, so simplifying negotiation could break old DTs. Unsupported bus formats fail atomic check. Probe assumes output port 1 for the next bridge, with legacy fallback only for `-ENODEV`.

## Test/Build Signals
Build requires `DRM_BRIDGE_CONNECTOR`, `DRM_PANEL_BRIDGE`, and legacy i.MX bridge helpers. Runtime signals include successful bridge connector creation, correct negotiation for RGB888/BGR888/GBR888/RGB666/RGB565 formats, and working legacy DTs using `interface-pix-fmt`.
