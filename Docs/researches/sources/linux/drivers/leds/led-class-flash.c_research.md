# Research: sources/linux/drivers/leds/led-class-flash.c

## Purpose
This file implements the common LED flash class layer. It adds sysfs attributes and helper APIs for flash brightness, strobe, timeout, duration, and fault reporting on top of a normal `struct led_classdev`.

## Important APIs/Data Structures
The main container is `struct led_classdev_flash`, which includes a base `led_classdev`, `struct led_flash_ops`, and `struct led_flash_setting` fields for brightness, timeout, and duration. Public entry points include `led_classdev_flash_register_ext()`, `devm_led_classdev_flash_register_ext()`, `led_set_flash_timeout()`, `led_set_flash_brightness()`, `led_update_flash_brightness()`, `led_get_flash_fault()`, and `led_set_flash_duration()`.

## Control Flow
Registration initializes optional sysfs groups according to implemented flash ops, installs a `flash_resume` callback, sets `LED_DEV_CAP_FLASH`, and delegates base registration to `led_classdev_register_ext()`. Sysfs store paths parse numeric input, clamp and align values, call driver operations, and update cached settings. Strobe writes remove active triggers before toggling hardware. Fault reads call the driver and format named fault bits.

## Dependencies
It depends on the LED core/class code, sysfs device attributes, LED flash ops macros, mutex protection through `led_access`, and optional driver callbacks.

## Integration Points
Flash LED drivers embed this class device and supply `led_flash_ops`. Camera-facing drivers often combine this file with V4L2 flash glue, while user space consumes the generated `/sys/class/leds/*/flash_*` files.

## Risks
The class trusts driver-provided min/max/step settings, so bad values affect clamping and alignment. Fault names must stay synchronized with UAPI bit definitions. Strobe and trigger removal interact with normal brightness state and must remain serialized by `led_access`.

## Test/Build Signals
Build coverage requires LED flash class users. Runtime signals include creation only of supported flash attributes, proper clamp/align behavior, trigger removal on strobe, correct resume reprogramming, and driver callback error propagation through sysfs.
