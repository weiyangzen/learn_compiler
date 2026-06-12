# Research: sources/linux/drivers/gpu/drm/panel/panel-sharp-ls043t1le01.c

## Purpose

This file implements a DRM MIPI-DSI driver for the Sharp LS043T1LE01 qHD panel using a Novatek NT35565-style command set. It handles a single two-lane DSI video-mode panel, a single `avdd` supply, reset GPIO sequencing, optional backlight linkage, and a fixed 540x960 display mode.

## Important APIs/Data Structures

`struct sharp_nt_panel` embeds `struct drm_panel`, stores the DSI device, `avdd` regulator, and reset GPIO. `sharp_nt_panel_init()` performs sleep exit, configures Novatek two-lane operation, and sets both MCU and RGB interface pixel formats to 24 bpp. `sharp_nt_panel_on()` and `sharp_nt_panel_off()` wrap display-on/off and sleep transitions. The panel is initialized with `drm_panel_init()` rather than `devm_drm_panel_alloc()`, while the containing state is allocated with `devm_kzalloc()`.

## Control Flow

Probe configures the DSI device for two RGB888 lanes with video mode, sync pulse, HSE, non-continuous clock, and no EOT packet. It allocates driver state, stores it as DSI driver data, calls `sharp_nt_panel_add()` to get `avdd`, get reset GPIO, initialize the panel object, resolve backlight, and add the panel, then attaches to the DSI host.

Prepare enables `avdd`, waits 20 ms, toggles reset high/low/high with short sleeps, calls the init sequence, then turns the display on. On failure it disables the regulator and drives reset low. Unprepare sends display off and sleep commands, disables the regulator, and drives reset low. Get-modes duplicates the fixed 540x960 mode and sets physical dimensions to 54 mm by 95 mm.

## Dependencies

The driver depends on Linux delay, GPIO, regulator, module, OF, MIPI display definitions, and DRM MIPI-DSI/panel APIs. Device tree must match `sharp,ls043t1le01-qhd`, provide an `avdd` regulator, a reset GPIO, and optionally a panel backlight phandle. The DSI host must support the exact two-lane video flags requested by the driver.

## Integration Points

The module registers as `panel-sharp-ls043t1le01-qhd`. It integrates with DRM through a `DRM_MODE_CONNECTOR_DSI` panel and with backlight through `drm_panel_of_backlight()`. `base.prepare_prev_first = true` signals the host/bridge ordering expectation that panel prepare should happen before the previous component is enabled.

## Risks

The reset GPIO request failure is downgraded by assigning `NULL`, but `devm_gpiod_get()` is not optional; this means the driver can continue without reset even after logging an error. That may be acceptable for some boards but risky for reliable initialization. Off commands clear low-power mode, while on/init force it, so mode flag state matters. The fixed Novatek register write for two-lane operation is hardware-specific and should not be reused for other LS043 variants without validation.

## Test/Build Signals

Build should cover DRM MIPI-DSI and panel support. Runtime validation should confirm DSI attach, successful `avdd` enable, reset sequencing, one 540x960 mode, and no errors from sleep exit, pixel-format, or display-on commands. Backlight presence should be checked through the DT panel backlight link rather than expecting an internally registered backlight device.
