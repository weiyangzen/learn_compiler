# Research: sources/linux/include/linux/lcd.h

## Purpose
`lcd.h` defines the LCD class-device abstraction for low-level LCD panel power, contrast, mode, and notification control. It lets LCD/backlight-style drivers expose panel controls through the device model.

## Important APIs/Data Structures
Power constants mirror blanking-style states: `LCD_POWER_ON`, deprecated reduced modes, and `LCD_POWER_OFF`. `struct lcd_properties` currently carries `max_contrast`. `struct lcd_ops` supplies callbacks for `get_power`, `set_power`, `get_contrast`, `set_contrast`, `set_mode`, and optional `controls_device`. `struct lcd_device` stores properties, `ops_lock`, `update_lock`, list entry, and embedded `struct device`. `struct lcd_platform_data` contains reset/power callbacks, bootloader-enabled state, delays, and opaque platform data.

## Control Flow
Drivers register an LCD device with `lcd_device_register()` or `devm_lcd_device_register()`, provide operations, and unregister explicitly or through devres. `lcd_set_power()` serializes `set_power()` with `update_lock` and tolerates absent operations. Notification helpers broadcast blanking and mode changes to matching LCD devices when the LCD class is reachable; otherwise they compile to stubs.

## Dependencies
The file depends on the Linux device model, mutexes, list handling through included device headers, and `CONFIG_LCD_CLASS_DEVICE`.

## Integration Points
Panel, framebuffer, and display drivers use this class to expose panel power/contrast controls. Display code can call `lcd_notify_blank_all()` and `lcd_notify_mode_change_all()` to synchronize LCD devices with display events.

## Risks
Locking is the main risk: `ops_lock` protects operation lifetime, while `update_lock` serializes power changes. Drivers must not use internal locks incorrectly. Deprecated reduced-power constants should not be used by new drivers. `controls_device` omission causes notifications to match all displays.

## Test/Build Signals
Build both reachable and non-reachable LCD class configurations. Runtime signals include sysfs/class registration, devm cleanup, power transition serialization, notification filtering by display device, and driver unload while class devices exist.
