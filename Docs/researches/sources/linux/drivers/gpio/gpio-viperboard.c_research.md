# Research: sources/linux/drivers/gpio/gpio-viperboard.c

## Purpose

This file implements the GPIO child driver for Nano River Technologies Viperboard devices. It exposes two independent 16-line GPIO chips, GPIO A and GPIO B, through gpiolib while using the parent Viperboard MFD and USB control transfers as the actual hardware transport. GPIO A has a configurable sampling clock selected by the `gpioa_freq` module parameter; GPIO B uses a compact direction/value protocol with big-endian masks.

## Important APIs/Data Structures

The central state is `struct vprbrd_gpio`, which embeds two `struct gpio_chip` instances, cached direction/value bitmaps for both banks, and a pointer to `struct vprbrd`. USB payload layouts are `struct vprbrd_gpioa_msg` and `struct vprbrd_gpiob_msg`. GPIO callbacks include `vprbrd_gpioa_get`, `vprbrd_gpioa_set`, `vprbrd_gpioa_direction_input`, `vprbrd_gpioa_direction_output`, and the matching GPIO B callbacks plus `vprbrd_gpiob_setdir`.

## Control Flow

`vprbrd_gpio_init` validates `gpioa_freq`, maps it to a Viperboard clock selector, and registers a platform driver. Probe retrieves the parent `struct vprbrd`, allocates `struct vprbrd_gpio`, fills both gpio chips, and registers them with `devm_gpiochip_add_data`. GPIO A operations build a GPIOA command in the shared parent buffer, then issue USB OUT and sometimes USB IN control messages. GPIO B operations build masked direction or value commands, cache input reads, and use the parent lock around USB access.

## Dependencies

The driver depends on gpiolib, platform device registration, USB control message helpers, mutex serialization, and `linux/mfd/viperboard.h` for parent state, request IDs, USB types, and timeout constants. Both chips are marked `can_sleep` because every non-cached hardware access can sleep in USB control I/O.

## Integration Points

It binds as the `"viperboard-gpio"` platform child of the Viperboard MFD. Its public integration surface is gpiolib, plus the `gpioa_freq` module parameter. The parent MFD supplies the USB device, shared transfer buffer, and lock. Consumers see two dynamically numbered gpio chips named `"viperboard gpio a"` and `"viperboard gpio b"`.

## Risks

The output direction and value caches are updated before some USB operations complete, so a failed control message can leave cached state different from hardware. GPIO A `set` silently ignores writes to input lines. GPIO B returns the raw USB return value on a short input transfer instead of normalizing to `-EREMOTEIO`. The shared parent buffer requires strict lock discipline; any future path that touches it without `vb->lock` would corrupt requests.

## Test/Build Signals

Source-level build signals are `subsys_initcall`, `module_exit`, `MODULE_ALIAS("platform:viperboard-gpio")`, and `MODULE_LICENSE("GPL")`. Useful runtime checks are successful creation of both 16-line gpiochips, rejection or fallback warning for invalid `gpioa_freq`, and USB error paths when control transfers return a short length.
