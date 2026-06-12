# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_rgb.c

## Purpose
`rockchip_rgb.c` implements the optional internal RGB output path used by Rockchip VOP/VOP2 controllers. It discovers non-subdriver RGB endpoints, creates a simple DRM encoder, attaches a panel or bridge through the DRM bridge connector helper, and maps connector bus formats to Rockchip output modes.

## Important APIs/Data Structures
- `struct rockchip_rgb` stores the parent device, DRM device, attached bridge, Rockchip encoder, connector storage, and output mode.
- `rockchip_rgb_encoder_atomic_check()` reads connector bus formats and sets `rockchip_crtc_state.output_mode` to P666, P565, or P888. It sets `output_type` to `DRM_MODE_CONNECTOR_LVDS`.
- `rockchip_rgb_init()` discovers the RGB sink from OF graph, initializes an encoder, adds helper callbacks, wraps panels in a bridge, attaches a bridge connector, records endpoint ID, and returns the RGB object.
- `rockchip_rgb_fini()` removes the panel bridge and cleans up connector and encoder resources.

## Control Flow
VOP/VOP2 call `rockchip_rgb_init()` when internal RGB output is supported or detected. The initializer scans the selected video port's endpoints, skips endpoints handled by Rockchip subdrivers, resolves a panel or bridge, creates a simple encoder, attaches helper functions, creates/attaches a bridge connector, stores `crtc_endpoint_id`, and returns either the object, `NULL` when no RGB sink exists, or an error pointer. During atomic check, the encoder translates bus format into the CRTC output mode consumed by VOP/VOP2 enable code.

## Dependencies
- Uses DRM bridge, panel, bridge connector, OF graph, simple encoder, probe helper, and atomic helper APIs.
- Uses `rockchip_drm_drv.h` for `rockchip_encoder`, `rockchip_crtc_state`, output-mode constants, and endpoint-subdriver filtering.
- Relies on media bus format constants for RGB565/RGB666/RGB888 selection.

## Integration Points
- Legacy VOP calls this when `VOP_FEATURE_INTERNAL_RGB` is present.
- VOP2 calls this when an RGB endpoint is found for a video port.
- `rgb->encoder.crtc_endpoint_id` is later used by VOP2 output mux logic.
- Panel or bridge endpoints become standard DRM connectors through `drm_bridge_connector_init()`.

## Risks
- `rockchip_rgb_fini()` cleans up `&rgb->connector`, but initialization stores the connector returned by `drm_bridge_connector_init()` in a local pointer rather than necessarily in `rgb->connector`; this mismatch is worth checking against the actual DRM object ownership model.
- The encoder reports `DRM_MODE_CONNECTOR_LVDS` as output type even for RGB-style bus formats, which is an established local convention but can be confusing for new integration.
- Returning `NULL` for no connected RGB endpoint is a normal non-error path; callers must distinguish it from `ERR_PTR`.
- Endpoint scanning skips subdrivers based on `rockchip_drm_endpoint_is_subdriver()`, so device-tree graph mistakes can hide intended RGB sinks.

## Test/Build Signals
- Build should catch DRM bridge connector and simple encoder API changes.
- Runtime tests should cover no RGB sink, panel-backed RGB, bridge-backed RGB, probe deferral, RGB565/RGB666/RGB888 bus formats, endpoint ID propagation, and cleanup on bind/unbind.
- Modeset validation should confirm VOP/VOP2 output mode matches connector bus format and that connector cleanup does not double-free or leak bridge connector resources.
