# Research: sources/linux/drivers/gpu/drm/panel/panel-sharp-lq101r1sx01.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the Sharp LQ101R1SX01, a high-resolution dual-link DSI panel. It registers a DRM panel only for the primary DSI link, references the secondary link through a `link2` phandle, programs panel registers through generic DSI writes, and configures a symmetrical left/right split for a fixed 2560x1600 mode.

## Important APIs/Data Structures

`struct sharp_panel` embeds `struct drm_panel` as `base`, stores `link1` and `link2` DSI devices, a single `power` regulator, and a mode pointer. `sharp_panel_write()` writes a 16-bit register offset plus an 8-bit value through `mipi_dsi_generic_write()` and follows it with DCS NOP. `sharp_setup_symmetrical_split()` configures column and page windows separately for left and right links. `sharp_panel_funcs` provides prepare, unprepare, and mode enumeration.

## Control Flow

Each DSI device probes with four RGB888 lanes and low-power mode. The primary link is identified by the presence of a `link2` phandle; when found, the driver gets the secondary DSI device, allocates and registers the DRM panel, obtains the `power` regulator, resolves backlight, and stores `link1`/`link2`. Both primary and secondary DSI devices attach to their hosts, but only the primary has a panel object.

Prepare enables the regulator, waits for power stabilization, exits sleep on link1, writes left-right split and command-mode setup registers, sets 24-bit pixel format, configures symmetrical column/page address ranges on both links, turns display on through link1, and waits six frames. Unprepare waits four frames, turns the display off, enters sleep, waits 120 ms, and disables the regulator. Get-modes duplicates the fixed 2560x1600 mode and sets physical size to 217 mm by 136 mm.

## Dependencies

The driver uses Linux regulator, OF phandle lookup, MIPI DSI, MIPI display command definitions, and DRM panel/mode APIs. Device tree must provide compatible `sharp,lq101r1sx01` and a `link2` phandle from the primary DSI node to the secondary DSI device. The primary node also needs a `power` regulator and may provide backlight configuration.

## Integration Points

The module registers as `panel-sharp-lq101r1sx01`. It integrates with DRM as one `DRM_MODE_CONNECTOR_DSI` panel but depends on two DSI device instances. Its split programming is an integration contract with the DSI hosts: the left link handles columns 0 through half-width minus one, and the right link handles half-width through the last column.

## Risks

The probe path is unusual because only one of the DSI endpoints owns the panel; code that assumes every attached DSI endpoint has driver data could misread the secondary side. `sharp_wait_frames()` depends on `drm_mode_vrefresh()` and warns if asked to wait too many frames. The driver currently supports only left-right split mode even though the hardware can support other split configurations. Most initialization commands are sent only through link1 except address-window setup, so panel behavior depends on how the controller mirrors or interprets link1 commands.

## Test/Build Signals

Build coverage should include MIPI-DSI and DRM panel support. Runtime testing should confirm that the secondary `link2` device is found, both DSI devices attach, one 2560x1600 mode is exposed, and both display halves show correct content without swapping or tearing. Logs for generic-write, DCS NOP, pixel-format, and column/page address errors are high-value bring-up signals.
