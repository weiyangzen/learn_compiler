# Research: sources/linux/drivers/gpu/drm/panel/panel-feiyang-fy07024di26a30d.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the Feiyang FY07024DI26A30-D LCD. It performs simple two-rail power sequencing, optional reset handling, a short vendor command initialization table, display on/off control, and publication of a fixed 1024x600 video mode.

## Important APIs/Data Structures

- `struct feiyang` is the driver state and contains the embedded `drm_panel`, the DSI device, two regulators (`dvdd`, `avdd`), and an optional reset GPIO.
- `struct feiyang_init_cmd` and `feiyang_init_cmds[]` hold seven two-byte initialization commands sent over DSI.
- `feiyang_default_mode` describes the preferred 1024x600 mode with a 55 MHz pixel clock.
- `feiyang_funcs` wires the DRM panel callbacks: `.prepare`, `.enable`, `.disable`, `.unprepare`, and `.get_modes`.
- `feiyang_driver` is the MIPI-DSI driver matching `feiyang,fy07024di26a30d`.

## Control Flow

- Probe allocates the panel object, stores the DSI pointer as driver data, gets `dvdd`, `avdd`, and optional `reset`, binds a DT backlight, adds the panel, configures DSI as four-lane RGB888 burst video, then attaches to the DSI host.
- `feiyang_prepare()` enables `dvdd`, waits 10 ms, enables `avdd`, waits 20 ms, toggles reset low/high with datasheet-labeled timing comments, waits 200 ms, then sends all two-byte vendor initialization commands.
- `feiyang_enable()` waits 200 ms and sends `MIPI_DCS_SET_DISPLAY_ON`.
- `feiyang_disable()` sends `MIPI_DCS_SET_DISPLAY_OFF`.
- `feiyang_unprepare()` sends display-off and sleep-in commands with error logging only, waits 200 ms, asserts reset low, disables `avdd`, waits 10 ms, and disables `dvdd`.
- Remove detaches the DSI endpoint and removes the DRM panel.

## Dependencies

- DRM panel, mode, and MIPI-DSI helpers implement panel registration, fixed-mode duplication, and DCS command transport.
- Linux regulator APIs supply the separate digital and analog rails.
- GPIO descriptor APIs provide optional reset control.
- Device tree supplies the compatible string, regulators, optional reset GPIO, and optional backlight node.

## Integration Points

- The panel attaches to a DSI host as a four-lane RGB888 video-burst peripheral.
- `drm_panel_of_backlight()` links the panel to a backlight provider so DRM can sequence brightness around panel enablement.
- The fixed mode is added to the connector by `feiyang_get_modes()`; no EDID, orientation, or alternate timings are discovered.
- The power sequence is encoded directly in prepare/unprepare, so board power rails and GPIO polarity must match the driver's assumptions.

## Risks

- If `avdd` enable fails after `dvdd` was enabled, `feiyang_prepare()` returns without disabling `dvdd`; this can leave the digital rail on after a partial prepare failure.
- Initialization command failures after regulators and reset are active return immediately without running the normal power-down path.
- The optional reset GPIO is used unconditionally through `gpiod_set_value()`. The gpiod helpers tolerate NULL optional descriptors, but board descriptions still need correct GPIO polarity if provided.
- The mode has no physical dimensions, so connector display size remains unspecified by this driver.

## Test/Build Signals

- Build signal: successful compilation of the MIPI-DSI driver and module alias for `feiyang,fy07024di26a30d`.
- Probe signal: `dvdd`, `avdd`, optional reset, and backlight acquisition must complete before `mipi_dsi_attach()`.
- Runtime signal: the connector should expose one 1024x600 preferred mode, and the panel should light only after the prepare plus enable delays.
- Failure signals include attach errors, missing regulators, failed DCS vendor command writes, or incorrect reset polarity causing a blank display.
