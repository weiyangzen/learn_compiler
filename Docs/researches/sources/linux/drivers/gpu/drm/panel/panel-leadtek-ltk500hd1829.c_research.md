# Research: sources/linux/drivers/gpu/drm/panel/panel-leadtek-ltk500hd1829.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for Leadtek LTK500HD1829 and LTK101B4029W-family panels. It shares the same driver logic while selecting variant-specific init tables and display modes through OF match data.

## Important APIs/data structures
`struct ltk500hd1829` stores the DRM panel, reset GPIO, `vcc` and `iovcc` regulators, device pointer, and `struct ltk500hd1829_desc`. The descriptor contains the fixed mode, a `struct ltk500hd1829_cmd` init array, and array length. `ltk500hd1829_funcs` supplies the panel callbacks.

## Control flow
`ltk500hd1829_probe()` allocates state, fetches descriptor data, requests reset and regulators, configures DSI as four-lane RGB888 video burst with LPM and no EoT, obtains a DT backlight, adds the panel, and attaches DSI. `prepare()` enables `vcc` then `iovcc`, toggles reset, writes each generic two-byte init command, exits sleep, waits 120 ms, and turns the display on. Error paths disable already-enabled supplies. `unprepare()` sends display-off and sleep-in, waits 120 ms, and disables regulators. `get_modes()` duplicates the descriptor mode.

## Dependencies
The driver depends on DRM panel/mode APIs, MIPI DSI generic/DCS helpers, required `vcc` and `iovcc` regulators, optional reset GPIO, and a DT-described backlight.

## Integration points
It registers as `panel-leadtek-ltk500hd1829` and binds to `leadtek,ltk101b4029w` or `leadtek,ltk500hd1829`. Display size and timing flow from the selected descriptor into the connector.

## Risks
The command arrays are long vendor-provided register scripts with limited semantic documentation. The DSI mode flags are common to all variants, so panels with different transport needs would require descriptor expansion. Remove detaches and unregisters the panel but does not explicitly unprepare, relying on DRM users to blank first.

## Test/build signals
Build should validate descriptor references and array sizes. Runtime signals include regulator acquisition, no generic-write failures, stable exit-sleep/display-on timing, expected fixed mode, backlight discovery, and clean detach/remove with both supported compatibles.
