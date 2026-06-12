# Research: sources/linux/drivers/gpu/drm/panel/panel-simple.c

## Purpose

This file is the generic DRM panel driver for simple panels that need fixed timing, basic power sequencing, optional DDC/EDID, optional backlight, and little or no vendor command programming. It supports many platform panels through a large OF match table and also supports a small set of DSI panels through `panel_desc_dsi` wrappers. It is the shared implementation for panels described by static descriptors or the generic `panel-dpi` device-tree binding.

## Important APIs/Data Structures

`struct panel_desc` is the central descriptor. It may contain fixed `drm_display_mode` entries or bounded `display_timing` entries, bpc, physical size, prepare/enable/disable/unprepare delays, bus format, bus flags, and connector type. `struct panel_desc_dsi` embeds `panel_desc` and adds DSI mode flags, pixel format, and lane count. `struct panel_simple` is runtime state: it embeds `struct drm_panel`, tracks the last unprepare time, stores the descriptor, `power` regulator, optional DDC adapter, optional enable GPIO, cached EDID, optional override mode, and panel orientation.

Important helper functions include `panel_simple_get_non_edid_modes()`, `panel_simple_parse_panel_timing_node()`, `panel_simple_override_nondefault_lvds_datamapping()`, `panel_dpi_probe()`, and `panel_simple_probe()`. Runtime PM callbacks `panel_simple_suspend()` and `panel_simple_resume()` implement the actual power-off and power-on sequences behind DRM panel prepare/unprepare.

## Control Flow

`panel_simple_probe()` resolves the descriptor from OF match data, or dynamically builds one for `panel-dpi` by parsing a `panel-timing` node. It validates connector-specific descriptor expectations, allocates the DRM panel, gets the `power` regulator and optional `enable` GPIO, reads panel orientation, resolves optional `ddc-i2c-bus`, parses a valid DT timing override when allowed, applies optional LVDS data-mapping override, enables runtime PM with autosuspend, links any backlight, and adds the panel.

DRM `.prepare` calls `pm_runtime_get_sync()`, which invokes resume if the device is suspended. Resume honors the minimum unprepare delay, enables the regulator, asserts the enable GPIO, and waits the descriptor prepare delay. `.enable` only waits the descriptor enable delay. `.disable` waits the descriptor disable delay. `.unprepare` marks last busy and puts runtime PM with autosuspend; the suspend callback deasserts enable, disables the regulator, records the unprepared time, and frees cached EDID.

Mode enumeration first reads EDID over DDC if available while temporarily powering the panel through runtime PM. It then adds non-EDID modes from an override mode, display timings, or fixed display modes. It fills connector display info with bpc, physical dimensions, bus format, bus flags, and orientation.

## Dependencies

The driver depends on Linux platform, OF, OF display timing, OF platform, I2C, GPIO, regulator, runtime PM, media bus format definitions, video timing helpers, and DRM EDID/panel/OF/MIPI-DSI APIs. Platform devices use the large `platform_of_match[]` table. DSI devices use `dsi_of_match[]` and require `CONFIG_DRM_MIPI_DSI` for DSI driver registration.

## Integration Points

The platform side registers a `platform_driver` named `panel-simple` with runtime PM ops and shutdown handling. The DSI side registers `panel-simple-dsi`, calls the same core `panel_simple_probe()`, then programs `dsi->mode_flags`, `dsi->format`, and `dsi->lanes` from `panel_desc_dsi` before attaching to the DSI host. The generic DRM panel API is the main consumer interface, while display controllers also consume connector display info, timings, EDID modes, and orientation.

The shutdown path explicitly disables and unprepares the panel if needed because many DRM modeset drivers historically did not shut panels down consistently. The comments warn that this pattern should not be copied into new panel drivers once modeset shutdown coverage is complete.

## Risks

Descriptor accuracy is the major risk. A wrong connector type, bus format, bus flag, delay, or mode affects many boards and may still compile cleanly. The driver supports either fixed modes or timings; descriptors that provide both are warned as bogus. Device-tree timing overrides are intentionally accepted only when they fit descriptor timing bounds. DDC probing temporarily powers panels, so regulator delays and autosuspend behavior can affect EDID reliability. The DSI support is intentionally minimal and cannot send panel-specific command sequences.

## Test/Build Signals

Build signals include compiling both the platform driver and, when enabled, the DSI registration path. Runtime validation should cover probe for static descriptors, `panel-dpi` dynamic descriptors, LVDS data-mapping overrides, DDC/EDID reads, orientation propagation, runtime PM autosuspend, and shutdown cleanup. For any new descriptor, useful checks are: one or more expected modes appear, connector physical size and bpc are correct, bus format/flags match the panel binding, prepare/unprepare delays are observed, and no warnings appear from descriptor validation.
