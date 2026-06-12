# Research: sources/linux/drivers/video/backlight/lcd.c

## Purpose
`lcd.c` implements the kernel LCD low-level control class. It provides class registration, sysfs attributes, notification fanout, and managed/unmanaged registration helpers used by LCD panel drivers in this directory.

## Important APIs/Data Structures
The file manages `struct lcd_device` instances on `lcd_dev_list` protected by `lcd_dev_list_mutex`. It exports `lcd_device_register()`, `lcd_device_unregister()`, `devm_lcd_device_register()`, `devm_lcd_device_unregister()`, `lcd_notify_blank_all()`, and `lcd_notify_mode_change_all()`. Sysfs attributes include `lcd_power`, `contrast`, and `max_contrast`, routed through driver-provided `lcd_ops`.

## Control Flow
Module init registers the `lcd` class. Registration allocates an LCD device, initializes class/parent/devdata/ops fields, registers it with the device core, and adds it to the global list. Sysfs stores parse numeric input and call the relevant LCD operation. Notification helpers walk the list and call optional callbacks on devices controlling a display. Unregister removes from the list and unregisters the device.

## Dependencies
It depends on the device model, class sysfs attributes, mutex/list APIs, and LCD public headers.

## Integration Points
LCD panel drivers call these helpers to create `/sys/class/lcd` devices. Display or framebuffer code can notify all registered LCDs of blanking and mode changes.

## Risks
Driver callbacks may fail or be absent, so sysfs paths must handle `-ENXIO` and parse errors. Global notification ordering follows list order and does not serialize with hardware-specific locks beyond the class mutex.

## Test/Build Signals
Build signals are successful `class_register()` and exported symbol use. Runtime signals include LCD device creation, sysfs read/write behavior, managed unregister cleanup, and blank/mode notifications reaching capable devices.
