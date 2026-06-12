# Research: sources/linux/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.h

## Purpose
This header declares the shared MIPI DSI state, SoC variant flags, conversion helpers, and TCON divider constant used by the sun6i DSI host and TCON integration.

## Important APIs/Data Structures
- `SUN6I_DSI_TCON_DIV` defines the fixed TCON divider relationship used by DSI timing.
- `struct sun6i_dsi_variant` records whether a variant has and programs a module clock.
- `struct sun6i_dsi` embeds DRM connector/encoder, MIPI host, clocks, regmap, regulator, reset, D-PHY, DRM/panel/device references, and variant pointer.
- `host_to_sun6i_dsi()`, `connector_to_sun6i_dsi()`, and `encoder_to_sun6i_dsi()` provide container conversions.

## Control Flow
The header has no executable flow. It defines the state and conversion contracts used by `sun6i_mipi_dsi.c` and `sun4i_tcon.c`.

## Dependencies
It depends on DRM connector, encoder, and MIPI DSI declarations.

## Integration Points
`sun4i_tcon.c` uses `SUN6I_DSI_TCON_DIV` and `encoder_to_sun6i_dsi()` to program TCON0 CPU-interface mode for DSI. The DSI implementation uses the container helpers for host, connector, and encoder callbacks.

## Risks
The header exposes internal DSI state to TCON code, so changes to `struct sun6i_dsi` fields such as `device` or format/lane assumptions can break timing setup.

## Test/Build Signals
Build signals are successful DSI/TCON compilation and type compatibility. Runtime coverage comes from DSI mode setup where TCON reads the attached MIPI device format and lane count.
