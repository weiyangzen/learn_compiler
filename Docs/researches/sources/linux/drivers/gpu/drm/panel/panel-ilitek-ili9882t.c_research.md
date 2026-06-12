# Research: sources/linux/drivers/gpu/drm/panel/panel-ilitek-ili9882t.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for panels using Ilitek ILI9882T-compatible controllers, plus a Tianma panel using an IL79900A command set and DSC. It supports descriptor-selected init callbacks, fixed display modes, optional DSC configuration, physical dimensions, bpc, format, mode flags, and DSI lane count.

The driver handles regulator sequencing for multiple panel rails, reset through an enable GPIO, long vendor initialization command streams, and the DRM panel lifecycle.

## Important APIs and Data Structures

- `struct panel_desc` describes one panel variant: display mode, optional `drm_dsc_config`, bpc, size, MIPI mode flags, pixel format, init callback, and lane count.
- `struct ili9882t` stores the `drm_panel`, DSI device, descriptor, orientation, four regulators (`pp3300`, `pp1800`, `avee`, `avdd`), reset/enable GPIO, and a mutable DSC config.
- `ili9882t_switch_page()` sends the ILI9882T page switch sequence, while `il79900a_switch_page()` sends the IL79900A page switch sequence.
- `tianma_il79900a_dsc` is a full DSC 1.2 configuration for a 1600x2560 panel with two slices and 8 bpc.
- `starry_ili9882t_init()` sends many ILI9882T vendor commands, exits sleep, waits, and turns display on.
- `tianma_il79900a_init()` sends IL79900A commands, packs PPS with `drm_dsc_pps_payload_pack()`, enables DSI DSC compression, exits sleep, and turns display on.
- `ili9882t_prepare()`, `ili9882t_disable()`, `ili9882t_unprepare()`, and `ili9882t_enable()` implement panel lifecycle sequencing.
- `ili9882t_get_modes()` duplicates the single descriptor mode and fills connector dimensions and bpc.

## Control Flow

Probe allocates `struct ili9882t`, fetches match data, reads panel orientation, obtains four named regulators and the `enable` GPIO, registers the DRM panel/backlight, configures the DSI host from the descriptor, copies DSC settings when present, attaches to the DSI host, and stores driver data.

Prepare drives the reset GPIO low, enables 3.3 V and 1.8 V rails, enables positive and negative bias rails, sends a DSI NOP to establish LP11 before releasing reset, toggles the reset line, then calls the descriptor init function. Failure unwinds bias and lower-voltage rails through labeled cleanup.

Disable switches to page 0, clears low-power mode, sends display-off and sleep-in, then waits 150 ms. Unprepare asserts reset/enable low and disables bias, 1.8 V, and 3.3 V rails with delays. Enable only delays 130 ms, leaving actual display-on inside the init callback.

## Dependencies

The driver depends on DRM panel, DRM connector/mode helpers, MIPI DSI multi-context helpers, DSC helpers, regulator and GPIO consumer APIs, OF matching, and DCS constants from `video/mipi_display.h`. DSC operation depends on the DSI host accepting PPS packets and compression mode commands.

## Integration Points

- Compatible strings in `ili9882t_of_match` select the Starry ILI9882T or Tianma TL121BVMS07/IL79900A descriptor.
- Device tree must provide `pp3300`, `pp1800`, `avdd`, `avee`, and `enable`; optional backlight and orientation are handled by DRM helpers.
- The DSI host receives descriptor lane count, RGB888 format, mode flags, and optional `dsi->dsc` data.
- Connector mode probing exposes one preferred fixed mode: 1200x1920 for Starry or 1600x2560 with DSC for Tianma.

## Risks

Power sequencing is sensitive because four rails and reset timing are manually ordered. In `ili9882t_prepare()`, if enabling `pp1800` fails after `pp3300` succeeds, the current code returns immediately rather than disabling `pp3300`; this is a notable cleanup risk when modifying or testing the path.

The init callbacks contain opaque vendor sequences and two distinct page-switch protocols. Accidentally using the wrong switch macro or changing a DSC field can break display bring-up. DSC parameters must remain consistent with mode timing, slice size, lane count, and host capabilities.

## Test and Build Signals

Build coverage should include DRM DSC support and MIPI DSI helpers. Static checks should verify descriptor DSC copying, regulator error paths, and format/lane settings.

Runtime validation should confirm regulator sequencing, reset timing, DSI attach, correct preferred mode, DSC PPS transmission on the Tianma panel, lack of accumulated DSI errors during init, and successful suspend/resume or repeated prepare/unprepare cycles. Visual tests should check full-frame scanout, color format, compression artifacts, and backlight timing.
