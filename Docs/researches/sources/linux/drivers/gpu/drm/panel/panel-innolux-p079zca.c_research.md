# Research: sources/linux/drivers/gpu/drm/panel/panel-innolux-p079zca.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for Innolux panels, including `innolux,p079zca` and `innolux,p097pfg`. It provides a descriptor-based implementation for fixed-mode DSI video panels with variant-specific supplies, mode timing, physical size, lane count, optional vendor initialization, and power-down delays.

## Important APIs and Data Structures

- `struct panel_desc` describes mode, bpc, size, DSI flags, pixel format, optional init callback, lane count, supply names, supply count, and panel-specific delays.
- `struct innolux_panel` stores the `drm_panel`, DSI link, descriptor, regulator bulk array, and optional enable GPIO.
- `innolux_panel_prepare()` performs regulator enable, enable GPIO timing, optional descriptor init, sleep-out, display-on, and final settle delay.
- `innolux_panel_unprepare()` sends display-off, sleep-in, optional sleep delay, disables enable GPIO, waits for optional power-down delay, then disables regulators.
- `innolux_panel_write_multi()`, `innolux_panel_init_cmd_multi()`, and `innolux_panel_switch_page()` wrap generic DSI writes for the P097PFG vendor register dump.
- `innolux_p097pfg_init()` sends a multi-page vendor sequence and returns accumulated DSI errors.
- `innolux_panel_get_modes()` duplicates the descriptor mode and fills connector physical size and bpc.

## Control Flow

Probe obtains the descriptor from OF match data, sets `dsi->mode_flags`, `dsi->format`, and `dsi->lanes`, then calls `innolux_panel_add()`. Add allocates the panel, allocates and fills the regulator bulk array from descriptor supply names, gets supplies, gets optional `enable` GPIO, sets optional backlight, registers the panel, and stores DSI driver data. Probe then attaches to the DSI host.

Prepare starts with enable low, enables the descriptor supplies, waits, asserts enable, waits again, runs the descriptor init callback if present, exits sleep, waits 120 ms, turns display on, and waits 5 ms. Unprepare performs the inverse DCS display-off/sleep path and then powers off.

The P079ZCA descriptor has one `power` supply and no custom init. The P097PFG descriptor has `avdd` and `avee` supplies, a long vendor init sequence derived from a working register dump, and a sleep-mode delay.

## Dependencies

The driver depends on regulator bulk APIs, GPIO consumer APIs, OF match data, DRM panel/mode helpers, MIPI DSI helpers, and DCS definitions. It expects a DSI video-mode host and optional DRM panel backlight integration.

## Integration Points

- Compatible strings are `innolux,p079zca` and `innolux,p097pfg`.
- Device tree supply names differ by descriptor: `power` for P079ZCA and `avdd`/`avee` for P097PFG.
- The optional `enable` GPIO is used as panel reset/enable control.
- The DSI host is configured for RGB888, 4 lanes, video sync pulse mode, and low-power command mode.
- Connector probing exposes either 768x1024 at 56.9 MHz or 1536x2048 at 229 MHz with physical dimensions from the descriptor.

## Risks

`innolux_panel_add()` treats a failed optional enable GPIO lookup as non-fatal by logging debug and clearing the pointer. That is fine for truly optional hardware but risky if a board needs the line for reset. The P097PFG init sequence is a register dump with a comment noting missing manufacturer sequencing, so it is inherently fragile.

The shared prepare timing is annotated for two panel families; adding variants with different timing requirements should extend descriptors rather than changing common delays blindly. Error handling in prepare powers off on init or DCS failures, so changes should keep regulator cleanup intact.

## Test and Build Signals

Build signal is successful compilation with DRM panel and MIPI DSI support. Static review should check supply name/count alignment, descriptor mode data, and optional GPIO handling.

Runtime signals are DSI attach success, regulator bulk enable/disable success, display-on after sleep-out, clean unprepare delay behavior, and exactly one mode reported. For P097PFG, hardware testing should focus on whether the vendor register dump is reliably accepted without the extra NOP/delay workaround failing intermittently.
