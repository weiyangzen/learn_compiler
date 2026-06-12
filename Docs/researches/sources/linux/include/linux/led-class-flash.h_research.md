# Research: sources/linux/include/linux/led-class-flash.h

## Purpose
`led-class-flash.h` extends the LED class for camera-flash and torch-capable LEDs. It adds flash-specific brightness, strobe, timeout, duration, and fault reporting contracts on top of `struct led_classdev`.

## Important APIs/Data Structures
Fault bits include over-voltage, timeout, over-temperature, short-circuit, over-current, indicator, under-voltage, input-voltage, and LED over-temperature conditions. `struct led_flash_ops` provides driver callbacks for brightness, strobe, timeout, fault, and duration operations. `struct led_flash_setting` stores min/max/step/current values. `struct led_classdev_flash` embeds `struct led_classdev`, callback ops, brightness/timeout/duration settings, and sysfs groups. `lcdev_to_flcdev()` converts from base LED classdev to flash classdev.

## Control Flow
Drivers register flash LEDs with `led_classdev_flash_register_ext()` or devm variants. Inline helpers validate the flash classdev pointer and delegate strobe operations to driver callbacks. Non-inline setters/getters update brightness, timeout, fault, and duration through the class implementation and constraints.

## Dependencies
The file depends on `linux/leds.h`, device model types, sysfs attribute groups, and V4L2-aligned fault bit semantics.

## Integration Points
Flash LED drivers expose hardware to the LED core and, indirectly, camera/V4L2 flash control code. Sysfs groups are sized by `LED_FLASH_SYSFS_GROUPS_SIZE`, and base LED registration/naming is inherited from the LED core.

## Risks
Fault bits must stay synchronized with V4L2 flash fault definitions. The inline `led_set_flash_strobe()` assumes `ops->strobe_set` exists once `fled_cdev` is non-null, so driver registration must enforce required callbacks. Unit mismatches are possible because brightness is in microamperes and timeout/duration are in microseconds.

## Test/Build Signals
Build with LED flash class support and representative flash drivers. Runtime signals include registration/unregistration, sysfs attributes, strobe enable/disable, brightness constraint enforcement, timeout behavior, duration setting, and fault reporting through LED and V4L2 paths.
