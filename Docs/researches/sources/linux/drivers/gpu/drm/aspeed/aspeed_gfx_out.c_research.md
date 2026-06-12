# Research: sources/linux/drivers/gpu/drm/aspeed/aspeed_gfx_out.c

## Purpose
`aspeed_gfx_out.c` creates the ASPEED GFX DRM connector and supplies a fixed no-EDID mode list.

## Important APIs/Data Structures
- `aspeed_gfx_get_modes()` adds no-EDID modes up to 800x600.
- `aspeed_gfx_connector_helper_funcs` provides `.get_modes`.
- `aspeed_gfx_connector_funcs` uses atomic connector helpers and standard fill/destroy callbacks.
- `aspeed_gfx_create_output()` initializes `priv->connector` as an unknown connector type.

## Control Flow
During driver load, output creation sets initial DPMS/polling fields, attaches helper functions, and initializes the DRM connector. Later, mode probing calls `get_modes()` and receives generated modes rather than reading EDID.

## Dependencies
It depends on DRM connector, EDID/no-EDID, atomic helper, and probe helper APIs plus the private `aspeed_gfx` state.

## Integration Points
The connector is passed to `drm_simple_display_pipe_init()` from the CRTC file, forming the single-output KMS pipeline.

## Risks
The connector is non-polled and lacks physical detection. Since all modes are generated without EDID, invalid hardware/display combinations are possible if mode limits in the driver change.

## Test/Build Signals
Probe the driver and verify a connector appears with 800x600 no-EDID modes, atomic connector state can reset/duplicate/destroy, and the simple pipe attaches successfully.
