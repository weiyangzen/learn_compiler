# Research: sources/linux/drivers/gpu/drm/panel/panel-himax-hx8279.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for panels based on the Himax HX8279 driver IC. It is descriptor-driven and programs multiple HX8279 register pages for MIPI timing, gate-driver muxing, analog and digital gamma, GOA timing/configuration, voltage setup, advanced engineering controls, and one- or two-DSI attachment.

## Important APIs/Data Structures

- `struct hx8279` is runtime state: embedded `drm_panel`, up to two DSI devices, two regulators, optional enable GPIO, required reset GPIO, selected descriptor, cached last register page, and skip flags for descriptor sections.
- `struct hx8279_panel_mode` combines a fixed `drm_display_mode`, bpc, and video-mode flag.
- `struct hx8279_panel_desc` is the central descriptor. It contains secondary DSI registration info, modes, lane count, voltage fields, GOA mux/config/timing fields, MIPI timing fields, engineering/gamma fields, and optional analog/digital gamma tables.
- `struct hx8279_goa_mux`, `struct hx8279_analog_gamma`, and `struct hx8279_digital_gamma` model the large page-programming tables.
- Register macros define the HX8279 page register and page-specific fields for page 0, 1, 2, 3, 5, 6, and digital gamma pages 7 through 12.
- `hx8279_panel_funcs` exposes disable, unprepare, prepare, enable, and get-modes callbacks.

## Control Flow

- Probe allocates panel state, gets and validates `vdd`/`iovcc` regulators, selects descriptor data, validates descriptor parameters, gets optional enable and required reset GPIOs, optionally registers a secondary DSI device from graph port 1, binds a backlight, adds the DRM panel, configures each DSI endpoint, and attaches each endpoint with devm DSI attach.
- `hx8279_check_params()` validates voltage minima, GOA mux values, GOA timing/config coherence, MIPI timing presence, gamma control bit ranges, and monotonic digital gamma curves. It also sets skip flags when a descriptor intentionally leaves sections empty.
- `hx8279_prepare()` enables regulators, asserts enable and reset, forces low-power DSI command mode on one or both DSI devices, calls `hx8279_on()` to program all descriptor sections, exits sleep mode, and waits 130 ms.
- `hx8279_on()` calls page-specific writers in order: MIPI config, GOA mux, analog gamma, GOA config, GOA timing, module voltage config, advanced config, and digital gamma.
- `hx8279_enable()` sends display-on. `hx8279_disable()` sends display-off. `hx8279_unprepare()` sends sleep-in, waits, clears low-power mode flags, and powers off reset/enable/regulators.
- `hx8279_get_modes()` duplicates all descriptor modes, marks them driver modes and preferred only when there is exactly one mode, and sets connector bpc and physical dimensions from the first mode.
- Supported descriptors are selected by `aoly,sl101pm1794fog-v15` and `startek,kd070fhfid078`.

## Dependencies

- DRM panel, connector, CRTC, mode, and MIPI-DSI helpers provide mode publication, panel callbacks, DSI command helpers, and DSI device registration/attach.
- Linux bitfield helpers are used heavily to pack register fields and validate descriptor values.
- OF graph APIs discover an optional secondary DSI host for split-DSI panels.
- Regulator bulk APIs manage `vdd` and `iovcc`; GPIO descriptor APIs manage enable/reset.
- Device tree supplies compatibles, regulators, reset GPIO, optional enable GPIO, optional backlight, and graph topology.

## Integration Points

- A descriptor maps a panel compatible to DSI lane count, fixed timing, voltage programming, gamma tables, and GOA/MIPI/engineering register values.
- The optional secondary DSI endpoint uses descriptor `dsi_info` and graph port 1 to attach a right-side DSI host alongside primary DSI0.
- Backlight integration is standard DRM panel backlight lookup.
- The DSI mode flags are assembled per attached DSI: non-continuous clock plus low-power command mode, with video and sync-pulse flags added when the first mode is marked video mode.
- Descriptor validation is an integration guard because some HX8279 fields may be one-time-programmed or otherwise dangerous to write incorrectly.

## Risks

- The GOA even timing writer loops over `goa_even_timing` but writes `desc->goa_odd_timing[i]`; this looks suspicious and should be reviewed against hardware expectations before relying on even timing descriptors.
- Validation catches plausibility, not correctness. A descriptor can pass checks while still programming wrong panel-specific electrical values.
- Digital gamma packing is nontrivial, and monotonicity checks depend on correct interpretation of high-bit ordering.
- Dual-DSI graph handling assumes port 1 is the secondary/right DSI; device tree topology mistakes can defer or fail probe.
- `hx8279_disable()` and `hx8279_enable()` ignore accumulated DSI errors and return 0, so command failures may be silent to panel core callers.

## Test/Build Signals

- Build signal: successful module build with OF matches for `aoly,sl101pm1794fog-v15` and `startek,kd070fhfid078`.
- Probe signal: regulator voltage support validation, descriptor validation, GPIO acquisition, optional secondary DSI registration, backlight binding, panel add, and DSI attach all succeed.
- Runtime signal: one 1200x1920 mode appears for current descriptors, prepare completes without accumulated DSI errors, and both DSI endpoints attach when a split topology is present.
- Failure signals include invalid DriverIC configuration, unsupported regulator voltage ranges, secondary DSI host deferral, DSI attach failure, and blank or distorted output after GOA/gamma descriptor changes.
