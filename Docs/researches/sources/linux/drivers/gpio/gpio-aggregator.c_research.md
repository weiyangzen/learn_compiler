# Research: sources/linux/drivers/gpio/gpio-aggregator.c

## Purpose
This driver creates virtual GPIO chips that forward operations to selected existing GPIO descriptors. It supports configfs/sysfs creation of aggregated devices and an OF-driven `gpio-delay` forwarder feature.

## Important APIs/Data Structures
- `struct gpio_aggregator` tracks requested lines, configfs state, lookup tables, IDs, and the backing platform device.
- `struct gpio_aggregator_line` represents one configured source line.
- `struct gpiochip_fwd` owns the virtual `gpio_chip`, forwarded descriptors, temporary bitmaps, locks, and optional delay timing data.
- Global `gpio_aggregator_idr` and `gpio_aggregator_lock` manage allocated aggregator IDs.

## Control Flow
Userspace or firmware describes source GPIOs. Configfs/sysfs paths parse names and offsets, build lookup tables and software nodes, register a platform device, then `gpio_aggregator_probe()` resolves descriptors and calls `gpiochip_fwd_create()`. The forwarding GPIO callbacks request, set direction, get/set values, handle multiple-line operations, forward `set_config()`, and translate `to_irq()` to backing descriptors.

## Dependencies
The file depends on configfs, platform devices, software nodes, GPIO consumer and driver APIs, gpiod lookup tables, IDR allocation, bitmaps, module reference management, and optional OF match data.

## Integration Points
It is selected by `CONFIG_GPIO_AGGREGATOR`, exports `gpiochip_fwd_get_gpiochip()` and `devm_gpiochip_fwd_alloc()`, registers a platform driver named `gpio-aggregator`, and exposes driver attributes for legacy sysfs creation.

## Risks
Lifetime management is complex because configfs groups, platform devices, lookup tables, software nodes, module references, and forwarded descriptors must be torn down in the right order. Deferred probing is intentionally handled differently for configfs-created devices. Forwarded multi-line operations need careful locking for sleeping and non-sleeping chips.

## Test/Build Signals
Build coverage requires configfs and gpiolib. Runtime signals include configfs group registration, sysfs attributes, successful descriptor resolution, virtual GPIO chip registration, and correct cleanup on device deletion or module exit.
