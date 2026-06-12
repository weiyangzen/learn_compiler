# Research: sources/linux/drivers/gpio/gpiolib-sysfs.h

## Purpose
This header declares GPIO sysfs chip lifecycle hooks and provides no-op stubs when sysfs GPIO support is disabled.

## Important APIs/Data Structures
It forward-declares `struct gpio_device` and declares `gpiochip_sysfs_register(struct gpio_chip *gc)` plus `gpiochip_sysfs_unregister(struct gpio_chip *gc)`. With `CONFIG_GPIO_SYSFS` disabled, inline stubs return success for register and do nothing for unregister.

## Control Flow
GPIO core code calls the register hook during chip registration and the unregister hook during chip teardown. Real implementations live in `gpiolib-sysfs.c`; stubs preserve common call sites in builds without sysfs GPIO.

## Dependencies
The header depends on the GPIO chip type being visible to includers, though it does not forward-declare `struct gpio_chip` in this snapshot. Behavior is gated by `CONFIG_GPIO_SYSFS`.

## Integration Points
It is the internal boundary between GPIO chip lifecycle management and the optional sysfs ABI. It lets GPIO core code remain agnostic to whether sysfs support is configured.

## Risks
As with other optional ABI stubs, successful registration when disabled means no sysfs nodes exist even though core registration proceeds. Includers must provide or include a declaration for `struct gpio_chip`.

## Test/Build Signals
Builds should cover sysfs enabled and disabled. With sysfs enabled, chip registration should create the expected class devices; with sysfs disabled, GPIO chip registration should still succeed without sysfs artifacts.
