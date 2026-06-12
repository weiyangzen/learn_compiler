# Research: sources/linux/drivers/gpu/drm/panel/panel-raydium-rm692e5.c

## Purpose
This driver supports RM692E5-equipped AMOLED DSI panels, specifically the Fairphone 5 BOE panel. It configures a 1224x2700 90 Hz DSC-only panel, manages three regulators, reset, DCS backlight, and post-DSC refresh-rate command selection.

## Important APIs/Data Structures
`struct rm692e5_panel` stores the DRM panel, DSI device, `drm_dsc_config`, three supplies (`vddio`, `dvdd`, `vci`), and reset GPIO. `rm692e5_on` emits the vendor generic command sequence. `rm692e5_prepare` packs DSC PPS, sends it with multi-context helpers, enables DSC compression mode, and writes the refresh-rate selector. Backlight ops use large DCS brightness get/set.

## Control Flow
Probe allocates the panel, gets three supplies and reset GPIO, sets 4-lane RGB888 DSI with no-EOT/non-continuous flags, creates a raw DCS backlight, adds the panel, assigns `dsi->dsc`, fills DSC 1.1 parameters, and attaches DSI. Prepare enables supplies, resets the panel, runs the vendor sequence, sends DSC PPS, enables DSC compression mode, waits, selects 90 Hz, and checks accumulated errors. Disable switches to page 0, sends display-off and sleep, and waits. Unprepare asserts reset and disables supplies.

## Dependencies
The file depends on DRM DSC helpers, MIPI DSI PPS/compression multi-context APIs, DRM panel/mode APIs, regulator bulk APIs, GPIO, and backlight.

## Integration Points
The compatible is `fairphone,fp5-rm692e5-boe`; the DSI driver name is `panel-rm692e5-boe-amoled`. Integration requires DSI host DSC support and accepts the hard-coded DSC config. The fixed mode is 1224x2700 with 90 Hz timing and 68x150 mm physical size.

## Risks
The code comments note a TODO for `slice_per_pkt = 2`, indicating a known DSC packetization gap. Any host that cannot support the chosen DSC slice layout will fail. The refresh rate selector is hard-coded to 90 Hz. Vendor commands are opaque and generated from downstream data.

## Test/Build Signals
Build needs DRM DSC helper symbols and MIPI DSI compression APIs. Runtime signals are DSI attach with `dsi->dsc`, successful PPS/compression commands, one preferred 1224x2700 mode, and functioning 12-bit DCS backlight.
