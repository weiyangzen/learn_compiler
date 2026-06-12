# Research: sources/linux/drivers/video/backlight/platform_lcd.c

## Purpose
This file provides a generic platform LCD power-control bridge. It turns board-supplied `struct plat_lcd_data` callbacks into a registered `lcd_device` so display users can control panel power through the Linux LCD class.

## Important APIs and Data Structures
`struct platform_lcd` stores the device pointer, registered `lcd_device`, platform data, cached LCD power value, and suspend state. `platform_lcd_ops` supplies `.get_power`, `.set_power`, and `.controls_device` callbacks.

The required external data structure is `struct plat_lcd_data` from `<video/platform_lcd.h>`, especially its `probe` and `set_power` callbacks. The driver registers with `devm_lcd_device_register()`.

## Control Flow
`platform_lcd_probe()` reads platform data, optionally runs the board-specific probe callback, allocates private state, registers an LCD device, stores driver data, and initializes power to `LCD_POWER_REDUCED`.

`platform_lcd_set_power()` converts LCD class power state plus suspend state into a simple boolean `lcd_power` argument for platform data. Suspend sets `suspended`, then reapplies cached power so hardware is turned off. Resume clears `suspended` and reapplies cached power.

## Dependencies
The driver depends on the LCD class, platform device core, devm allocation, and board platform data. It has no device-tree parser and no direct register access; all hardware behavior is delegated to platform callbacks.

## Integration Points
This integrates legacy board files with the LCD class. `controls_device` reports ownership when the LCD platform device's parent matches the queried display device, letting display stacks associate a panel power-control device with a display.

## Risks
The driver assumes `pdata->set_power` is valid and does not null-check it. It also caches the requested LCD class state even while suspended, which is intended but can surprise code expecting set-power calls to reflect hardware state directly. Because all hardware behavior is external, validation depends heavily on board callback correctness.

## Test and Build Signals
Compile with LCD class and a platform device using `platform-lcd`. Runtime signals include LCD device registration, board callback invocation during probe, suspend/resume calls forcing hardware off and restoring state, and correct `controls_device` matching for the parent display device.
