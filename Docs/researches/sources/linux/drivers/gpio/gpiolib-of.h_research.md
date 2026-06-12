# Research: sources/linux/drivers/gpio/gpiolib-of.h

## Purpose
This header declares the devicetree GPIO backend interface and stubs for non-OF builds. It lets generic gpiolib code call OF-specific lookup, count, chip lifecycle, and flag-translation helpers without scattering preprocessor conditionals.

## Important APIs/Data Structures
Declared APIs are `of_find_gpio()`, `of_gpiochip_add()`, `of_gpiochip_remove()`, `of_gpiochip_instance_match()`, `of_gpio_count()`, and `of_gpiochip_get_lflags()`. It also declares `extern struct notifier_block gpio_of_notifier` for dynamic OF GPIO hog notifications.

## Control Flow
When `CONFIG_OF_GPIO` is enabled, callers reach the implementations in `gpiolib-of.c`. Otherwise, inline stubs return no GPIO mapping, success for no-op chip add/remove, false for instance matching, zero counts, or `-ENOENT` for flag translation.

## Dependencies
The header depends on basic error/type definitions, notifier declarations, and forward declarations for OF nodes, firmware-node reference args, GPIO chips, descriptors, and devices.

## Integration Points
It is included by GPIO core registration and firmware lookup code. Dynamic OF support uses `gpio_of_notifier` to connect devicetree reconfiguration events with GPIO hog management.

## Risks
Stub behavior must match generic lookup expectations. In particular, `of_gpio_count()` returning zero in non-OF builds should not be interpreted as a valid GPIO count. The notifier declaration is unconditional, so build configurations must ensure users only reference it when the implementation is available.

## Test/Build Signals
Builds should cover `CONFIG_OF_GPIO=y` and `CONFIG_OF_GPIO=n`. Runtime checks in OF-enabled systems should show devicetree GPIO lookup and GPIO chip registration using the real implementation.
