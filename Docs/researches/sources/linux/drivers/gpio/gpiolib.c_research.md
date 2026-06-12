# Research: sources/linux/drivers/gpio/gpiolib.c

## Purpose

`gpiolib.c` is the core implementation of Linux GPIO descriptor and chip management. It registers GPIO chips, creates the `gpiochipN` devices and character devices, exposes descriptor-based consumer APIs, handles legacy integer-number mapping, coordinates firmware and platform lookup, manages line request/free/configuration, implements scalar and array GPIO I/O, and connects GPIO lines to IRQ, pinctrl, sysfs, cdev, ACPI, OF, software-node, and debugfs support.

## Important APIs/Data Structures

The file operates primarily on `struct gpio_device`, `struct gpio_chip`, `struct gpio_desc`, and `struct gpio_array` from `gpiolib.h`. Global registries include the GPIO ID allocator, `gpio_devices` list protected by `gpio_devices_lock` plus `gpio_devices_srcu`, and the platform `gpio_lookup_list` protected by `gpio_lookup_lock`.

Registration APIs include `gpiochip_add_data_with_key()`, `gpiochip_remove()`, `gpio_device_find()`, `gpio_device_find_by_label()`, `gpio_device_find_by_fwnode()`, `gpio_device_get()`, and `gpio_device_put()`. Descriptor mapping helpers include `gpio_to_desc()`, `desc_to_gpio()`, `gpiod_hwgpio()`, `gpiod_to_chip()`, and `gpiochip_get_desc()`.

Consumer APIs include `gpiod_get()`, `gpiod_get_index()`, optional variants, `fwnode_gpiod_get_index()`, `gpiod_count()`, `gpiod_get_array()`, `gpiod_put()`, and `gpiod_put_array()`. I/O and configuration APIs include direction setters, raw/logical get/set functions, array get/set functions, debounce, transitory state, active-low toggling, consumer-name updates, and can-sleep variants.

IRQ integration is exposed through `gpiod_to_irq()`, `gpiochip_lock_as_irq()`, `gpiochip_unlock_as_irq()`, `gpiochip_enable_irq()`, `gpiochip_disable_irq()`, `gpiochip_reqres_irq()`, and `gpiochip_relres_irq()`.

## Control Flow

Chip registration in `gpiochip_add_data_with_key()` allocates a `gpio_device`, assigns an ID and global base, initializes SRCU domains, descriptor storage, labels, notifiers, valid masks, line names, pin ranges, OF/ACPI mappings, hogged lines, IRQ masks, irqchip state, shared-line state, and finally device/char-device setup if gpiolib has already initialized. Error handling unwinds in reverse order. Removal through `gpiochip_remove()` unregisters sysfs, frees hogs and IRQs, removes the device from the global list, clears `gdev->chip` under SRCU, tears down shared/irqchip/firmware/pinctrl state, unregisters the cdev/device, and releases the `gpio_device`.

Consumer acquisition starts in `gpiod_get*()` or `fwnode_gpiod_get_index()`, then `gpiod_find_and_request()` searches OF, ACPI, software node, secondary fwnode, and optionally platform lookup tables. Shared GPIOs can redirect lookup through shared proxy setup. A found descriptor is requested with `gpiod_request()`, configured by `gpiod_configure_flags()`, and then notifies line-state subscribers.

Scalar I/O validates descriptors, enforces sleepability expectations, applies active-low/open-drain/open-source semantics, and calls chip callbacks under SRCU. Array I/O first tries a cached `gpio_array` fast path with chip `get_multiple`/`set_multiple`, then falls back to per-chip grouping with temporary bitmaps. Direction/configuration paths update descriptor flags and emit line-state notifications.

Initialization happens in `gpiolib_dev_init()` via `core_initcall`, registering the GPIO bus, stub driver, chrdev region, deferred chip devices, and OF dynamic notifier. Debugfs initialization creates `/sys/kernel/debug/gpio`.

## Dependencies

The file depends on Linux core locking, device model, fwnode, OF, ACPI, irqdomain/irqchip, pinctrl, bitmap, id allocator, character-device, seq_file, debugfs, tracepoints, and GPIO public headers. Local dependencies include `gpiolib-acpi.h`, `gpiolib-cdev.h`, `gpiolib-of.h`, `gpiolib-shared.h`, `gpiolib-swnode.h`, `gpiolib-sysfs.h`, and `gpiolib.h`. Many regions are guarded by `CONFIG_PINCTRL`, `CONFIG_GPIOLIB_IRQCHIP`, `CONFIG_OF_GPIO`, `CONFIG_ACPI`, `CONFIG_GPIO_CDEV`, `CONFIG_DEBUG_FS`, and related options.

## Integration Points

GPIO chip drivers integrate by filling `struct gpio_chip` callbacks and calling chip registration helpers. GPIO consumers integrate through descriptor APIs, firmware properties, lookup tables, or arrays. Firmware integration maps OF/ACPI/software-node GPIO references to descriptors. IRQ integration maps GPIO offsets into IRQ domains and tracks GPIO lines reserved as interrupts. Userspace integration flows through sysfs compatibility, GPIO cdev line events, device notifiers, and debugfs state dumps.

## Risks

The main risks are lifetime and concurrency. `gpio_device` can remain alive after the chip disappears, so all paths must use SRCU and handle `NULL` chips. Descriptor flags are updated by many subsystems and must preserve request, IRQ, open-drain/source, cdev, and hog semantics. Array fast paths depend on descriptor order, mask correctness, active-low inversion, and chip grouping. Removal ordering is delicate because sysfs, cdev users, irqchip state, firmware maps, shared proxies, and pin ranges all hold different references. Sleepability is another risk: non-can-sleep APIs warn if a chip may sleep, but incorrect driver callbacks can still violate atomic context.

## Test/Build Signals

Build signals include successful GPIO core builds across OF, ACPI, cdev, sysfs, pinctrl, irqchip, and debugfs configurations. Runtime signals include registering/removing gpiochips, successful `gpiod_get()` lookup from firmware and lookup tables, direction and value operations, array get/set paths with and without `get_multiple`/`set_multiple`, IRQ mapping and lock/unlock paths, GPIO hog setup/free, `/sys/kernel/debug/gpio` output, and cdev line-state notifications on request/release/config changes.
