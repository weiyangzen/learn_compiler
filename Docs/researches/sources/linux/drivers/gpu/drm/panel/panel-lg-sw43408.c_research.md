# Research: sources/linux/drivers/gpu/drm/panel/panel-lg-sw43408.c

## Purpose
This file implements a DRM MIPI-DSI panel driver for LG SW43408/LH546WF1-ED01 panels. The panel requires DSC, a dedicated DCS backlight path, and a detailed power/reset/programming sequence.

## Important APIs/data structures
`struct sw43408_panel` stores the embedded DRM panel, DSI link, bulk regulators, reset GPIO, and `drm_dsc_config`. `sw43408_supplies[]` describes `vddi` and `vpnl` with load hints. `sw43408_program()` packs and sends DSC PPS data using `drm_dsc_pps_payload_pack()` and DSI PPS/compression helpers. Backlight is registered with `sw43408_backlight_ops`.

## Control flow
`sw43408_probe()` allocates state, configures four-lane RGB888 LPM DSI, registers regulators/reset/backlight through `sw43408_add()`, fills DSC parameters, attaches `dsi->dsc`, and attaches to DSI. `prepare()` enables supplies, waits, toggles reset, then runs `sw43408_program()`. Programming sends gamma/TE/control commands, exits sleep, writes command pages, enables display, temporarily leaves LPM to send the PPS, then enables DSC compression. `unprepare()` sends display-off and sleep-in, asserts reset, and disables supplies. `get_modes()` reports fixed 1080x2160 timing.

## Dependencies
Dependencies include DRM panel/probe helpers, MIPI DSI multi-context APIs, DRM DSC helpers, backlight core, reset GPIO, and `vddi`/`vpnl` regulators.

## Integration points
It binds to legacy `lg,sw43408` and `lg,sw43408-lh546wf1-ed01`. It sets `base.prepare_prev_first = true`, creates a platform backlight device, and exposes a DSI connector that requires host DSC support.

## Risks
DSC is mandatory; hosts without compatible DSC/PPS handling will not light the panel. `sw43408_program()` mutates DSI mode flags around PPS transfer, so ordering with host state matters. Several commands are vendor-specific and lightly documented. Reset GPIO polarity uses asserted-high during unprepare.

## Test/build signals
Build should include DRM DSC helpers. Runtime validation must check regulator loads, reset sequence, DSI attach with `dsi->dsc`, PPS transmission, compression-mode enablement, DCS brightness writes, fixed 1080x2160 mode, and clean poweroff.
