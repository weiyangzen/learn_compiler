# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6d7aa0.c

## Purpose
This file implements a shared MIPI DSI DRM panel driver for Samsung S6D7AA0-controller LCD panels, covering LSL080AL02, LSL080AL03, and LTL101AT01 variants through per-panel descriptors.

## Important APIs/Data Structures
`struct s6d7aa0` holds the DRM panel, DSI device, reset GPIO, two supplies, and selected descriptor. `struct s6d7aa0_panel_desc` provides panel type, init/off function pointers, fixed mode, DSI flags, bus flags, backlight support, and password-level behavior. Backlight operations use 8-bit DCS brightness.

## Control Flow
Probe selects descriptor data from OF match, gets `power` and `vmipi` regulators, gets reset GPIO, configures four-lane RGB888 video burst DSI with descriptor flags, optionally obtains external backlight, creates DSI backlight fallback for variants that support it, adds the panel, and attaches. `prepare()` enables supplies, resets, and calls the descriptor init function, which unlocks command pages and sends variant-specific setup before display-on. `disable()` runs the descriptor off function and then display-off/sleep-in. `unprepare()` asserts reset and disables supplies.

## Dependencies
The driver uses DRM panel/modes, MIPI DSI multi-context helpers, regulator bulk APIs, GPIO descriptors, Linux backlight, and OF match data.

## Integration Points
It binds to `samsung,lsl080al02`, `samsung,lsl080al03`, and `samsung,ltl101at01`. The mode and optional backlight behavior are entirely descriptor-driven, making this file a variant aggregator.

## Risks
`s6d7aa0_prepare()` does not disable regulators if initialization fails after reset. The password lock helper has reversed byte values for `use_passwd3` relative to the first two password registers, so descriptor correctness is critical. Some init paths call display-on inside the descriptor and again in the common `on()` path.

## Test/Build Signals
Build with DRM_MIPI_DSI and BACKLIGHT. Runtime validation should cover all three compatibles, their fixed modes, DSI flag differences, external-versus-fallback backlight behavior, and absence of accumulated DSI errors from descriptor init/off sequences.
