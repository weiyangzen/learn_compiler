# Research: sources/linux/drivers/gpu/drm/panel/panel-startek-kd070fhfid015.c

## Purpose
This file implements a MIPI DSI DRM panel driver for the Startek KD070FHFID015 1200x1920 panel. It handles two power supplies, reset and enable GPIOs, DSI initialization commands, fixed mode advertisement, and a DCS brightness backlight.

## Important APIs/data structures
`struct stk_panel` stores the fixed mode pointer, backlight, DRM panel, enable/reset GPIOs, DSI device, and two supplies (`iovcc`, `power`). `stk_panel_init()` performs soft reset, sleep-out, generic vendor register writes, brightness setup, pixel format, and address-window setup. `drm_panel_create_dsi_backlight()` registers a raw 0-255 DCS backlight with read and update callbacks.

## Control flow
Probe configures DSI as four-lane RGB888 video mode with LPM, allocates state, calls `stk_panel_add()`, and attaches to the DSI host. Panel add resolves regulators and GPIOs, creates the DSI backlight, initializes and adds the DRM panel. `prepare()` sets reset and enable values, enables `iovcc`, then `power`, toggles enable/reset with delays, runs the init sequence, and sends display-on. `unprepare()` sends display-off and sleep-in, disables regulators, drops reset, and sets the enable GPIO. `get_modes()` duplicates the 1200x1920 mode.

## Dependencies
The driver depends on DRM panel/modes, MIPI DSI multi-context helpers, DCS definitions, backlight, GPIO, regulator bulk APIs, OF match data, and delay helpers.

## Integration points
The DSI driver matches `startek,kd070fhfid015`. DRM connectors receive one preferred 1200x1920 mode with dimensions. The raw backlight is attached directly to the panel through `panel.backlight`.

## Risks
`stk_panel_probe()` removes the panel on `mipi_dsi_attach()` failure but then returns 0 unconditionally, which can hide host attach failures. Backlight get/update temporarily clear and set `MIPI_DSI_MODE_LPM`; errors before restoring flags can leave mode flags changed. The unprepare path sets `enable_gpio` to 1 after disabling supplies, while prepare starts by setting it to 0; polarity must match board wiring. Vendor register writes are minimal but still panel-specific.

## Test/build signals
Build with MIPI DSI and backlight support. Runtime validation should check that failed DSI attach is visible, regulators and GPIO polarity match hardware, the fixed 1200x1920 mode is advertised, display-on succeeds after init, and DCS brightness get/set work while preserving DSI mode flags.
