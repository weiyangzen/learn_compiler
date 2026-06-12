# Research: sources/linux/drivers/gpu/drm/panel/panel-feixin-k101-im2ba02.c

## Purpose

This file implements a DRM MIPI-DSI driver for the Feixin K101 IM2BA02 LCD panel. It provides bulk regulator sequencing, reset timing, a large vendor register initialization table, display on/off handling, and a fixed 800x1280 preferred mode.

## Important APIs/Data Structures

- `struct k101_im2ba02` contains the embedded `drm_panel`, the DSI device, three bulk regulators, and the reset GPIO.
- `regulator_names[]` defines the required supplies: `dvdd`, `avdd`, and `cvdd`.
- `struct k101_im2ba02_init_cmd` represents two-byte command/data writes. `k101_im2ba02_init_cmds[]` contains the page selection, password, lane, sequence, VCOM, power, gamma, GIP, and sleep-out command stream.
- `timed_cmds[]` contains delayed display-related commands, with the enable path using the tear-on command entry after display-on.
- `k101_im2ba02_default_mode` advertises the fixed 800x1280 mode and 136 mm by 217 mm size.
- `k101_im2ba02_funcs` implements the DRM panel callbacks.

## Control Flow

- Probe allocates state, assigns the bulk regulator supply names, gets the three regulators and reset GPIO, binds an optional backlight, adds the panel, configures DSI as four-lane RGB888 video mode, and attaches to the host.
- `k101_im2ba02_prepare()` enables all regulators, waits 30 ms, toggles reset high/low/high with 50 ms and 200 ms waits, then sends every two-byte initialization command.
- If an initialization write fails, prepare drives reset low, waits 50 ms, and disables all regulators.
- `k101_im2ba02_enable()` waits 150 ms, sends display-on, waits 50 ms, then writes the timed command `{ 0x35, 0x00 }`.
- `k101_im2ba02_disable()` sends display-off.
- `k101_im2ba02_unprepare()` sends display-off and sleep-in with error logging, waits 200 ms, drives reset low, waits 20 ms, and disables the bulk regulators.
- `get_modes()` duplicates and publishes the single preferred mode.

## Dependencies

- DRM panel and MIPI-DSI helpers provide registration, fixed-mode publication, DSI attach, and DCS buffer writes.
- Linux regulator bulk APIs manage the three power rails atomically at prepare/unprepare time.
- GPIO descriptor APIs provide reset control.
- Device tree supplies the compatible `feixin,k101-im2ba02`, regulators, reset GPIO, and optional backlight.

## Integration Points

- The DSI host sees a four-lane RGB888 video-mode peripheral with no explicit burst/sync-pulse flags beyond `MIPI_DSI_MODE_VIDEO`.
- DRM connectors get mode timing, physical dimensions, and preferred-mode marking from `k101_im2ba02_get_modes()`.
- Backlight sequencing is handled by DRM's panel backlight support outside the vendor command table.
- The init table programs panel pages and gamma/GIP values directly, so it is the main integration surface for panel-specific electrical behavior.

## Risks

- The command table is large, mostly vendor-specific, and only partially commented; incorrect edits could affect voltages, gamma, gate timing, or lane setup.
- `timed_cmds[0]` contains a display-on command but is not used by name; this can confuse future maintenance because enable uses DCS display-on plus `timed_cmds[1]`.
- DSI writes use fixed two-byte buffers, including commands such as `0x11` with a dummy parameter; this matches the existing table but should not be generalized without panel documentation.
- The unprepare path logs DCS errors but continues power-down, so a failed sleep-in may not prevent regulator shutdown.

## Test/Build Signals

- Build signal: successful compilation and OF module table entry for `feixin,k101-im2ba02`.
- Probe signal: three regulators and reset GPIO are found, backlight binding succeeds if present, and `mipi_dsi_attach()` returns success.
- Runtime signal: a single 800x1280 preferred mode with 136x217 mm dimensions is visible, and prepare/enable complete without DSI write errors.
- Failure signals include bulk regulator errors, failed command writes during the long init table, DSI attach failure, or a blank panel after reset timing changes.
