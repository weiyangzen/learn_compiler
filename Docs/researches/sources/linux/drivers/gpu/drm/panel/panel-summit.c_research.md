# Research: sources/linux/drivers/gpu/drm/panel/panel-summit.c

## Purpose
This file implements a compact MIPI DSI DRM panel driver for the Apple Summit display panel. It primarily exposes a fixed non-desktop display mode and a raw DCS brightness backlight.

## Important APIs/data structures
`struct summit_data` stores the DSI device, backlight device, and DRM panel. `summit_mode` defines a narrow 60x2008 fixed mode and computes the pixel clock from porch totals and 60 Hz. `summit_set_brightness()` sends the current backlight brightness through `mipi_dsi_dcs_set_display_brightness()`. `summit_panel_funcs` only implements `get_modes()`.

## Control flow
Probe allocates a devm DRM panel, stores driver data, reads `max-brightness` from device properties, registers a raw backlight with that maximum, adds the panel, and attaches to DSI. `get_modes()` marks the connector as non-desktop, updates the connector property, and uses `drm_connector_helper_get_modes_fixed()` for the fixed mode. Remove detaches DSI and removes the panel. PM suspend sets brightness to zero, and resume calls `summit_set_brightness()`.

## Dependencies
The driver depends on DRM panel/modes, DRM probe helper fixed-mode support, MIPI DSI and DCS brightness commands, backlight, device property APIs, OF/mod device table support, and simple PM ops.

## Integration points
The DSI driver matches `apple,summit`. The host must configure DSI transport externally because this driver does not set lanes, format, or mode flags. Backlight behavior is internal to the driver and controlled by `max-brightness` DT/property data. The connector is flagged non-desktop for DRM userspace.

## Risks
There are no prepare/unprepare or enable/disable hooks, so power sequencing must be handled elsewhere. Probe fails if `max-brightness` is missing. Brightness updates do not guard against a detached or suspended DSI link beyond PM callbacks. The unusual 60x2008 mode and non-desktop flag are tightly tied to the target hardware.

## Test/build signals
Build with MIPI DSI, backlight, and DRM probe helper support. Runtime checks include property-based maximum brightness, DSI attach/detach, connector non-desktop property, fixed mode exposure, brightness update on backlight changes, and suspend/resume brightness restoration.
