# Research: sources/linux/drivers/video/fbdev/omap/lcd_ams_delta.c

## Purpose
This file provides legacy OMAP framebuffer panel support for the Amstrad E3/Delta videophone LCD. It defines fixed LCD timing metadata, controls panel enable GPIOs, and optionally registers a Linux LCD class device for power and contrast control.

## Important APIs/Data Structures
The main data object is `static struct lcd_panel ams_delta_panel`, with 480x320 geometry, 12 bpp, 16 data lines, timing values, and enable/disable callbacks. Power and contrast state is packed in the global `ams_delta_lcd`, using `AMS_DELTA_LCD_POWER` and `AMS_DELTA_MAX_CONTRAST`. When `CONFIG_LCD_CLASS_DEVICE` is enabled, `ams_delta_lcd_ops` exposes `get_power`, `set_power`, `get_contrast`, and `set_contrast`.

## Control Flow
`ams_delta_panel_probe()` obtains `vblen` and `ndisp` GPIO descriptors, optionally registers an LCD class device, initializes default contrast, powers the LCD on through OMAP PWL registers, and calls `omapfb_register_panel()`. `ams_delta_panel_enable()` asserts `ndisp` and `vblen`; `ams_delta_panel_disable()` deasserts them in reverse order. Power control writes OMAP PWL enable and clock registers only on state transitions.

## Dependencies
The file depends on `omapfb.h` for `struct lcd_panel` and registration, GPIO descriptors for panel lines, OMAP1 IO helpers for PWL control, and optionally `linux/lcd.h` for the LCD class interface. It is a platform driver named `lcd_ams_delta`.

## Integration Points
The panel registers itself with the singleton-style legacy `omapfb_register_panel()` API. `omapfb_main.c` later consumes the timing fields and enable/disable callbacks when the framebuffer platform device probes.

## Risks
Power/contrast state is global and not protected by locking. The LCD class device path is compile-time optional, but helper functions are still called with a possibly null `lcd_device` pointer because the helpers do not dereference it. GPIO names must match board/platform data. PWL register writes are OMAP1-specific and not abstracted.

## Test/Build Signals
Build requires the legacy OMAP fbdev panel configuration and GPIO support; LCD class behavior depends on `CONFIG_LCD_CLASS_DEVICE`. Runtime confirmation is the platform driver binding to `lcd_ams_delta`, successful GPIO acquisition, LCD class registration if enabled, and `omapfb` reporting the `ams-delta` panel.
