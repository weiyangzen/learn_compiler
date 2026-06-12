# Research: sources/linux/drivers/gpu/drm/bridge/waveshare-dsi.c

## Purpose
This I2C driver supports the Waveshare DSI-to-DPI bridge. It creates a DRM bridge, attaches a MIPI DSI peripheral to the upstream DSI host, wraps a downstream panel as a bridge, and exposes a raw backlight device controlled through I2C registers.

## Important APIs/Data Structures
- `struct ws_bridge` stores the embedded DRM bridge, downstream panel bridge, backlight device, device pointer, and 8-bit `regmap`.
- `ws_bridge_attach_dsi()` creates and attaches a `mipi_dsi_device` with RGB888 video mode, non-continuous clock, and lane count from DT endpoint data with a fallback to 2 lanes.
- `ws_bridge_bridge_funcs` provides attach, enable, and disable callbacks.
- `ws_bridge_bl_ops` writes brightness through bridge registers.

## Control Flow
Probe allocates bridge state, initializes I2C regmap, finds the remote panel on port 1, creates a panel bridge, registers a backlight, writes initial control registers, sets connector type to DPI, registers the DRM bridge, and then attaches to the DSI host found from port 0. Bridge attach links the downstream panel bridge. Enable writes register `0xad` to enable output and turns on backlight; disable turns off backlight and clears the output register. Backlight updates invert the 0-255 brightness value into register `0xab` and commit with register `0xaa`.

## Dependencies
The file depends on I2C, regmap, backlight core, DT graph helpers, DRM bridge/panel helpers, DRM OF helpers, and MIPI DSI APIs. Device-tree graph ports identify the upstream DSI host and downstream panel.

## Integration Points
It joins a DSI host to a DPI panel through DRM bridge chaining, while registering a local backlight device named after the I2C device. It relies on `drm_of_find_panel_or_bridge()` and `devm_drm_panel_bridge_add()` for panel integration.

## Risks
Several `regmap_write()` calls ignore return values, so I2C failures during initialization, enable, disable, or backlight update may be invisible to DRM. Falling back to 2 lanes preserves old DT compatibility but can hide malformed lane descriptions. The bridge hardcodes RGB888 and video mode flags, so panels needing different formats or clock behavior are not supported by this file.

## Test/Build Signals
Build coverage requires DRM bridge, MIPI DSI, panel bridge, backlight, I2C, and regmap support. Runtime signals include successful DSI host lookup, panel bridge creation, DSI attach, backlight registration, visible panel enable/disable through register `0xad`, and brightness changes through registers `0xab`/`0xaa`.
