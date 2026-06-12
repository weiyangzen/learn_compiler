# Research: sources/linux/drivers/gpu/drm/panel/panel-jdi-lt070me05000.c

## Purpose

This file implements a DRM MIPI-DSI panel driver for the JDI LT070ME05000 WUXGA panel. It manages two regulators, enable/reset/DCDC GPIOs, panel initialization over DSI, a DCS-backed backlight device, and a fixed 1200x1920 video-mode display.

## Important APIs and Data Structures

- `regulator_names` defines the required supplies: `vddp` and `iovcc`.
- `struct jdi_panel` stores the DRM panel, DSI device, regulator bulk array, enable/reset/DCDC GPIOs, backlight device, and fixed mode pointer.
- `jdi_panel_init()` enables low-power command mode, soft-resets the panel, configures pixel format, column/page address, display control, CABC, sleep-out, and vendor interface settings.
- `jdi_panel_on()` sends display-on; `jdi_panel_off()` sends display-off and sleep-in while continuing power-down even if display-off fails.
- `jdi_panel_prepare()` enables regulators and GPIOs, initializes the panel, turns it on, and unwinds power on failure.
- `jdi_panel_disable()` and `jdi_panel_enable()` map DRM panel state to backlight disable/enable.
- `dsi_dcs_bl_get_brightness()` and `dsi_dcs_bl_update_status()` implement DCS brightness read/write through a registered raw backlight device.
- `jdi_panel_probe()` configures DSI lanes, RGB888 format, video-mode flags, allocates the panel, adds resources, and attaches to the host.

## Control Flow

Probe sets the DSI host parameters to 4 lanes, RGB888, video HSE/video mode, and non-continuous clock. It allocates the panel, stores DSI driver data, requests regulators and GPIOs, registers a DCS backlight, adds the DRM panel, and attaches to the DSI host.

Prepare enables both supplies, waits, enables the DCDC GPIO, releases reset, enables the panel GPIO, runs the DSI initialization sequence, and sends display-on. If init or display-on fails, it disables regulators and returns GPIOs to the off/reset state. Enable turns the registered backlight on. Disable turns it off. Unprepare sends display-off/sleep-in, disables regulators, and asserts GPIOs off/reset.

Mode probing duplicates a fixed 1200x1920 mode at 155493 kHz and fills connector physical dimensions as 95 mm by 151 mm.

## Dependencies

The driver depends on DRM panel/mode helpers, MIPI DSI helpers, regulator bulk APIs, GPIO consumer APIs, Linux backlight registration, OF matching, and DCS definitions from `video/mipi_display.h`.

## Integration Points

- OF compatible string is `jdi,lt070me05000`.
- Device tree must provide `vddp`, `iovcc`, `enable`, `reset`, and `dcdc-en` resources.
- The driver creates its own DCS backlight device rather than consuming `drm_panel_of_backlight()`.
- The DSI host consumes 4-lane RGB888 video-mode configuration with non-continuous clock.
- Connector probing exposes a single 1200x1920 mode with physical dimensions.

## Risks

The backlight implementation toggles DSI low-power mode around brightness reads and writes, so brightness operations can interfere with panel command mode if called while the panel is off or the host is not ready. `jdi_panel_off()` intentionally ignores display-off errors to continue power-down, which favors recovery but hides shutdown command failures.

The prepare path uses very short GPIO delays after DCDC/reset/enable transitions. Board-level power hardware may require those timings to remain exact. Failure cleanup disables regulators before driving GPIOs low/reset, matching current code but worth reviewing if sequencing changes.

## Test and Build Signals

Build signal is successful compilation with DRM panel, MIPI DSI, regulator, GPIO, and backlight support. Static review should verify bulk regulator names, GPIO polarity, DCS brightness callbacks, and prepare failure unwind.

Runtime validation should confirm DSI attach, regulator/GPIO sequencing, panel init command success, preferred 1200x1920 mode, DCS brightness get/set, and repeated suspend/resume. Visual checks should cover full active area, 24-bit color format, CABC-off behavior, and no stale pixels when the backlight is enabled.
