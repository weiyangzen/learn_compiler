# Research: sources/linux/drivers/gpu/drm/panel/panel-boe-tv101wum-nl6.c

## Purpose

This file implements a shared DRM MIPI-DSI panel driver for BOE TV101WUM-NL6 and several closely related 1200-wide tablet panels. It handles panel-specific DCS initialization tables, common four-rail power sequencing, reset/enable GPIO control, fixed mode advertisement, orientation reporting, backlight binding, and MIPI-DSI attach/remove.

## Important APIs/Data Structures

- `struct panel_desc` describes each supported panel: fixed mode pointer, bpc, physical size, DSI mode flags, pixel format, init callback, lane count, and sequencing quirks such as `discharge_on_disable` and `lp11_before_reset`.
- `struct boe_panel` is runtime state: embedded `drm_panel`, DSI device, descriptor, panel orientation, four regulators (`pp3300`, `pp1800`, `avdd`, `avee`), and the enable GPIO.
- `nt36523_switch_page()` and `nt36523_enable_reload_cmds()` are helpers for NT36523-style page-based vendor command programming.
- Panel init callbacks include `boe_tv110c9m_init()`, `inx_hj110iz_init()`, `boe_init()`, `auo_kd101n80_45na_init()`, `auo_b101uan08_3_init()`, and `starry_qfh032011_53g_init()`.
- Descriptor/mode pairs cover `boe,tv101wum-nl6`, `auo,kd101n80-45na`, `boe,tv101wum-n53`, `auo,b101uan08.3`, `boe,tv105wum-nw0`, `boe,tv110c9m-ll3`, `innolux,hj110iz-01a`, and `starry,2081101qfh032011-53g`.

## Control Flow

- Probe allocates the panel state, retrieves the compatible's descriptor, applies descriptor-defined DSI lanes/format/mode flags, initializes common resources through `boe_panel_add()`, stores driver data, and attaches to the DSI host.
- `boe_panel_add()` gets all four regulators, gets the `enable` GPIO, initializes the panel as `prepare_prev_first`, reads orientation from DT, binds the backlight, and registers the DRM panel.
- `boe_panel_prepare()` drives enable low, enables `pp3300` and `pp1800`, waits, enables `avdd` and `avee`, optionally sends a DSI NOP to force LP11 before reset, toggles the enable GPIO, and calls the descriptor-specific init function.
- Init callbacks send long vendor DCS command sequences, generally ending with sleep-out/display-on style commands as appropriate for the panel family.
- `boe_panel_enable()` performs a final 130 ms delay.
- `boe_panel_disable()` clears low-power mode, sends display-off and sleep-in, restores low-power mode, waits 150 ms, and returns accumulated DSI command status.
- `boe_panel_unprepare()` powers down GPIO and regulators in one of two orders depending on `discharge_on_disable`.
- `boe_panel_get_modes()` duplicates the descriptor mode, marks it preferred, sets display size and bpc, and forwards orientation to the connector.

## Dependencies

- DRM connector, CRTC mode, panel, and MIPI-DSI helpers provide mode handling, panel callbacks, orientation propagation, and DCS multi-command helpers.
- Linux regulator APIs provide four board rails named `avdd`, `avee`, `pp3300`, and `pp1800`.
- GPIO descriptor APIs control the panel enable/reset-style line.
- Device tree supplies compatible selection, power resources, `enable-gpios`, optional backlight, and panel orientation.

## Integration Points

- Each DT compatible maps to a `panel_desc`, which selects the fixed mode, DSI transport parameters, initialization command table, and power-down quirks.
- DSI hosts receive descriptor-defined lane count, RGB888 format, and flags such as video mode, sync pulse, HSE, burst, low-power mode, and non-continuous clock.
- DRM connectors receive a single preferred fixed mode plus bpc, physical dimensions, and orientation.
- Backlight integration is delegated to the standard DRM panel backlight lookup.
- The optional LP11-before-reset path is an explicit bridge/host integration quirk for panels that need a DSI idle state before GPIO toggling.

## Risks

- The file contains multiple large vendor command streams with limited semantic documentation; changes can affect power, gamma, timings, or controller state in panel-specific ways.
- Error unwind in `boe_panel_prepare()` disables `pp1800`, `avdd`, and `avee` on later failures but does not disable `pp3300` on the `poweroff1v8` path, leaving a possible partial-power condition after some errors.
- GPIO naming says `enable`, but it is used as the panel reset/enable sequencing line; DT polarity must match the coded high/low pulses.
- Shared code covers several compatibles with subtle sequencing differences, so adding a variant must choose quirk flags carefully.
- `boe_panel_disable()` manipulates DSI low-power mode flags around DCS off/sleep commands; host drivers that interpret mode flags differently can expose timing-sensitive failures.

## Test/Build Signals

- Build signal: successful module build with the OF table containing all supported compatibles and a `panel-boe-tv101wum-nl6` MIPI-DSI driver.
- Probe signal: all four regulators, enable GPIO, orientation, optional backlight, panel add, and DSI attach must succeed.
- Runtime signal: the selected compatible exposes one preferred mode with descriptor bpc and dimensions, and prepare runs the correct init callback without accumulated DSI errors.
- Failure signals include missing regulator/GPIO resources, orientation parse errors, failed DSI NOP on LP11-required panels, DSI attach failure, and blank display after command-table or power-order changes.
