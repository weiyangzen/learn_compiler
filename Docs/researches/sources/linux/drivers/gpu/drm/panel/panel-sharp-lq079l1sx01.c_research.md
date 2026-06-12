# Research: sources/linux/drivers/gpu/drm/panel/panel-sharp-lq079l1sx01.c

## Purpose

This file implements a DRM MIPI-DSI driver for the Sharp LQ079L1SX01 panel. It is a dual-link DSI panel driver: the primary DSI endpoint locates and registers a secondary DSI device, sends symmetric DCS commands to both links, exposes a fixed 1536x2048 mode, and uses device-tree backlight integration.

## Important APIs/Data Structures

`struct sharp_panel` embeds `struct drm_panel`, stores two DSI devices in `dsi[2]`, holds an optional reset GPIO, a bulk regulator array, and a fixed mode pointer. `sharp_supplies[]` names four required supplies: `avdd`, `vddio`, `vsp`, and `vsn`. The driver uses `mipi_dsi_dual_dcs_write_seq_multi()` for commands that must be sent to both DSI links. The panel callbacks are prepare, unprepare, and get_modes.

## Control Flow

Probe allocates the panel, gets all supplies, gets optional reset GPIO, discovers the second DSI host from graph port 1, registers a secondary DSI device named `sharp-link1`, stores the primary DSI as link 0, resolves a DT backlight, adds the DRM panel, then configures and attaches both DSI devices. Each link uses four RGB888 lanes and video mode with low-power commands.

Prepare enables supplies, waits 24 ms, optionally resets the panel, waits 32 ms, sends exit-sleep to both links, waits 120 ms, writes brightness, power-save, and control-display commands to both links, then sends display-on. Unprepare sends display-off, waits, sends sleep mode, waits 150 ms, optionally drives reset high, and disables all supplies. Mode enumeration uses the fixed 1536x2048 preferred mode and `drm_connector_helper_get_modes_fixed()`.

## Dependencies

The driver depends on Linux GPIO, OF graph, regulator, delay, module, MIPI display, and DRM connector/DSI/panel/helper APIs. Device tree must provide compatible `sharp,lq079l1sx01`, the four named supplies, optional reset GPIO, backlight binding, and a graph connection to the second DSI host. The display pipeline must support two four-lane DSI links for a single panel.

## Integration Points

The module registers a `mipi_dsi_driver` named `panel-sharp-lq079l1sx01`. It integrates with DRM via one panel object on the primary DSI device while managing both link attachments internally. Backlight comes from `drm_panel_of_backlight()`, so brightness hardware may be external rather than driven by this file after initialization.

## Risks

The dual-link topology is the main risk: failure to find the second graph endpoint, failure to register the secondary DSI device, or inconsistent host capabilities prevents probe or display bring-up. `sharp_panel_prepare()` returns 0 without checking `dsi_ctx.accum_err`, so DSI command failures during startup may be logged by lower layers but not propagated. The reset GPIO is optional, but the panel may not reliably initialize without it on some boards. The fixed mode and split assumptions must match hardware routing.

## Test/Build Signals

Build should include OF graph and MIPI-DSI helper support. Runtime signals are successful secondary host lookup, successful attachment of both DSI links, one 1536x2048 preferred mode, and correct backlight phandle resolution. Hardware validation should test repeated power cycles, ensure both halves of the panel light and update, and inspect logs for DSI command errors that this driver does not return from prepare.
