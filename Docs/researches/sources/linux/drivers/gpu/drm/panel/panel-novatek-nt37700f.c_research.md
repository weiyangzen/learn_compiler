# Research: sources/linux/drivers/gpu/drm/panel/panel-novatek-nt37700f.c

## Purpose
This generated-style driver supports a Tianma panel using the Novatek NT37700F DSI controller. It exposes a fixed 1080x2160 60 Hz mode, panel command initialization, one regulator, reset GPIO handling, and a DCS-managed 11-bit backlight.

## Important APIs/Data Structures
`struct nt37700f_tianma` stores the `drm_panel`, DSI pointer, `power` regulator, and reset GPIO. `nt37700f_tianma_panel_switch_page` writes the vendor page selector. `nt37700f_tianma_on` is the vendor init sequence. Panel callbacks are `prepare`, `unprepare`, `disable`, and `get_modes`. Backlight callbacks use `mipi_dsi_dcs_set_display_brightness_large` and `mipi_dsi_dcs_get_display_brightness_large`.

## Control Flow
Probe allocates state with `devm_kzalloc`, gets the `power` regulator and reset GPIO, sets DSI to 4 lanes RGB888 with burst/non-continuous/LPM flags, initializes and adds a DRM panel, creates an internal DCS backlight, and attaches the DSI device. Prepare enables the regulator, resets the panel, runs the command stream, exits sleep, and turns the display on. Disable sends display-off, waits 50 ms, enters sleep, and waits 100 ms. Unprepare asserts reset and disables the regulator.

## Dependencies
The driver uses DRM panel/probe helpers, MIPI DSI multi-context helpers, DCS brightness helpers, regulator, GPIO, backlight, and OF matching.

## Integration Points
The OF compatible is `novatek,nt37700f`. The DSI host receives fixed 4-lane RGB888 settings. `drm_connector_helper_get_modes_fixed` publishes the single fixed mode. `prepare_prev_first` requests panel prepare before the previous bridge where applicable.

## Risks
The init sequence is generated from vendor data and lacks semantic checks. Backlight access toggles DSI LPM state and assumes the host can switch command transfer mode reliably. If initialization fails, prepare asserts reset but does not explicitly disable the regulator, leaving cleanup to later lifecycle handling.

## Test/Build Signals
Compilation should cover backlight and DRM MIPI DSI APIs. Runtime validation should confirm DSI attach, reset polarity, DCS large brightness reads/writes, and the fixed 1080x2160 mode through connector probing.
