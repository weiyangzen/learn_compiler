# Research: sources/linux/drivers/leds/Kconfig

## Purpose
This Kconfig file is the main configuration menu for the Linux LED subsystem. It defines the core LED framework switches, class extensions such as flash and multicolor, KUnit coverage, and the large sorted set of platform/SPI/userspace LED driver options. It also includes subordinate Kconfig files for flash, RGB, triggers, blink, and Simatic LEDs.

## Important APIs/Data Structures
- `LEDS_GPIO_REGISTER` exposes built-in GPIO LED registration support for architecture code.
- `LEDS_EXPRESSWIRE` is a standalone bool selected by protocol-style flash drivers and depends only on `GPIOLIB`.
- `NEW_LEDS` gates the primary LED subsystem menu.
- `LEDS_CLASS`, `LEDS_CLASS_FLASH`, and `LEDS_CLASS_MULTICOLOR` enable the sysfs LED class and class extensions.
- `LEDS_BRIGHTNESS_HW_CHANGED` enables the `brightness_hw_changed` sysfs attribute.
- Individual `config LEDS_*` symbols model concrete drivers and encode dependencies such as `I2C`, `SPI`, `OF`, MFD parents, architecture gates, or `COMPILE_TEST`.

## Control Flow
Configuration starts with independent helper symbols, then enters `menuconfig NEW_LEDS`. Inside `if NEW_LEDS`, the file declares common LED class features, KUnit tests, and driver choices. Near the end, it delegates specialized driver menus through `source` directives, including `drivers/leds/flash/Kconfig` and `drivers/leds/blink/Kconfig`.

## Dependencies
Core class features depend on `LEDS_CLASS` or `NEW_LEDS`. Hardware drivers add bus and parent-device dependencies, for example `I2C`, `SPI`, `OF`, `MFD_*`, `GPIOLIB`, `PINCTRL`, and platform architecture symbols. Flash-related drivers are separated into the flash Kconfig and are reachable only through `LEDS_CLASS_FLASH`.

## Integration Points
The file feeds Kbuild through symbols consumed by `drivers/leds/Makefile` and subdirectory Makefiles. It also integrates with sysfs LED class behavior, V4L2 flash support through subordinate flash options, and device-tree based platform probing through `OF` dependencies.

## Risks
Incorrect dependencies can expose drivers without required bus, MFD, regmap, GPIO, or OF support. Because many options are tristate, symbol dependency mistakes can also create invalid module combinations. Subdirectory menus must remain reachable only when their class prerequisites are available.

## Test/Build Signals
Build validation is mostly Kconfig coverage: selecting `NEW_LEDS`, `LEDS_CLASS`, and specific `LEDS_*` symbols should cause the matching objects in Makefiles to build. `LEDS_KUNIT_TEST` provides a direct KUnit signal when `KUNIT` and `LEDS_CLASS` are enabled.
