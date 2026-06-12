# Research: sources/linux/drivers/gpu/drm/panel/panel-sharp-ls060t1sx01.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the Sharp LS060T1SX01 1080p video-mode panel. It controls four separate power rails, reset sequencing, a short DCS initialization sequence, fixed 1080x1920 timing, and device-tree backlight linkage.

## Important APIs/Data Structures

`struct sharp_ls060` embeds `struct drm_panel` and stores the DSI device, four regulators (`vddi`, `vddh`, `avdd`, and `avee`), and reset GPIO. `sharp_ls060_on()` and `sharp_ls060_off()` handle the DCS command transitions. `sharp_ls060_panel_funcs` provides prepare, unprepare, and get_modes. The fixed mode `sharp_ls060_mode` describes a 1080x1920 panel with 75 mm by 132 mm physical size.

## Control Flow

Probe allocates the managed panel, gets each named regulator individually, gets a required reset GPIO initialized high, stores DSI driver data, configures four RGB888 lanes with video burst, no EOT packet, and non-continuous clock, resolves a backlight through `drm_panel_of_backlight()`, adds the panel, and attaches to the DSI host.

Prepare enables `vddi`, then `avdd`, then `avee`, then `vddh`, with microsecond sleeps between rails. It resets the panel and sends the on sequence: enter low-power mode for commands, write `0xbb 0x13`, send memory start, exit sleep, wait 120 ms, set display on, and wait 50 ms. Error paths unwind already-enabled supplies in reverse order and set reset high. Unprepare sends display off and sleep commands, disables `vddh`, waits, disables `avee` and `avdd`, drives reset high, and disables `vddi`.

## Dependencies

The driver depends on Linux delay, GPIO, OF, regulator, module, MIPI display definitions, and DRM MIPI-DSI/panel/mode APIs. Device tree must match `sharp,ls060t1sx01`, define all four supplies, provide a reset GPIO, and optionally provide a panel backlight phandle. The DSI host must support the configured four-lane RGB888 video burst mode.

## Integration Points

The module registers as `panel-sharp-ls060t1sx01`. DRM integration is a `DRM_MODE_CONNECTOR_DSI` panel with one preferred 1080x1920 mode. Backlight is external/DT-linked through `drm_panel_of_backlight()`. Mode information is added by duplicating the fixed mode and setting connector physical dimensions from that mode.

## Risks

The multi-rail sequence is order-sensitive and has asymmetric delays; regulator naming or board rail dependency mistakes can produce hard-to-debug bring-up failures. `sharp_ls060_off()` returns void and ignores `dsi_ctx.accum_err`, so shutdown DSI failures are not propagated. The initialization sequence is short and vendor-specific; if the panel requires additional board-specific setup, the driver has no descriptor layer to vary commands.

## Test/Build Signals

Build coverage should include DRM MIPI-DSI, GPIO, regulator, and panel support. Runtime signals include successful acquisition of all four regulators, reset GPIO, backlight phandle resolution, DSI attach, and one preferred 1080x1920 mode. Hardware tests should repeatedly prepare/unprepare the panel and monitor rail sequencing, reset polarity, and DSI errors around exit-sleep and display-on.
