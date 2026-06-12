# Research: sources/linux/drivers/gpio/gpio-mmio.c

## Purpose
This file implements the generic memory-mapped GPIO helper and, when enabled, a platform driver for simple MMIO GPIO controllers. It supports data-only registers, set/clear pairs, direction registers, endian variants, optional pinctrl delegation, and multi-line get/set operations.

## Important APIs/Data Structures
The exported API is `gpio_generic_chip_init(struct gpio_generic_chip *, const struct gpio_generic_chip_config *)`. The implementation fills `struct gpio_generic_chip` fields such as register pointers, cached output data `sdata`, cached direction `sdir`, bit width, endian flags, function pointers, and a raw spinlock. Internal helpers include register accessors for 8/16/32/64-bit and big-endian 16/32-bit I/O, `gpio_mmio_line2mask()`, get/set variants, direction variants, and platform resource mapping.

## Control Flow
`gpio_generic_chip_init()` validates register size, initializes the chip and lock, chooses GPIO count, configures I/O callbacks based on `dat`, `set`, `clr`, and flags, chooses register accessors, configures direction callbacks, enables optional pinctrl-backed request/free behavior, reads initial data, and reads or synchronizes initial direction state. The optional platform probe maps named resources `dat`, `set`, `clr`, `dirout`, and `dirin`, derives flags from firmware properties, initializes a generic chip, applies optional label and legacy base, and registers it.

## Dependencies
The file depends on gpiolib, `linux/gpio/generic.h`, MMIO accessors, platform/device property APIs, optional pinctrl consumer APIs, and OF matching for generic compatible strings when `CONFIG_GPIO_GENERIC_PLATFORM` is enabled.

## Integration Points
Many other GPIO drivers in this work item call `gpio_generic_chip_init()` instead of implementing basic get/set/direction logic. The platform driver binds `"basic-mmio-gpio"` and OF compatibles such as `brcm,bcm6345-gpio`, `wd,mbl-gpio`, `ni,169445-nand-gpio`, `intel,ixp4xx-expansion-bus-mmio-gpio`, and `opencores,gpio`.

## Risks
Configuration is highly flag-sensitive: incorrect `GPIO_GENERIC_*` flags can invert bit order, select the wrong readback source, or expose unsupported directions. Big-endian mirrored multi-get has custom bit mirroring and deliberately avoids a complex set-register readback case. Register size must be a power of two and fit in `unsigned long`, so unsupported widths fail probe. The platform `"gpio-mmio,base"` property is explicitly not intended for device tree sources.

## Test/Build Signals
Build signals include successful compilation of the exported symbol and, if enabled, the generic platform driver. Runtime tests should cover single data register, set-only register, set/clear pair, dirout/dirin variants, unreadable direction, big-endian byte order, mirrored bit order, multi-get/set, and pinctrl-backed request/free.
