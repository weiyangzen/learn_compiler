# Research: sources/linux/drivers/gpio/gpiolib-acpi-core.c

## Purpose
This file implements the ACPI firmware-node backend for Linux GPIO descriptors. It translates ACPI `GpioIo` and `GpioInt` resources into `struct gpio_desc`, registers ACPI GPIO event interrupts from `_AEI`, provides ACPI GPIO operation-region access, and exposes helper APIs used by GPIO consumers and ACPI-aware drivers.

## Important APIs/Data Structures
The main internal state is `struct acpi_gpio_chip`, which is attached to an ACPI handle with `acpi_attach_data()` and owns operation-region connections, event descriptors, and deferred IRQ-registration linkage. `struct acpi_gpio_event` tracks one `_AEI` event line, including ACPI method handle, Linux IRQ, trigger flags, wake capability, and the owned GPIO descriptor. `struct acpi_gpio_info` carries parsed firmware direction, polarity, triggering, debounce, wake, and quirk data into consumer lookups.

Exported or externally declared APIs include `acpi_gpio_get_irq_resource()`, `acpi_gpio_get_io_resource()`, `acpi_gpiochip_request_interrupts()`, `acpi_gpiochip_free_interrupts()`, `acpi_dev_add_driver_gpios()`, `acpi_dev_remove_driver_gpios()`, `devm_acpi_dev_add_driver_gpios()`, `acpi_find_gpio()`, `acpi_dev_gpio_irq_wake_get_by()`, `acpi_gpiochip_add()`, `acpi_gpiochip_remove()`, and `acpi_gpio_count()`.

## Control Flow
GPIO chip registration calls `acpi_gpiochip_add()`, which allocates ACPI chip state, attaches it to the ACPI handle, installs a GPIO address-space handler, and clears ACPI dependencies. Interrupt setup later enters `acpi_gpiochip_request_interrupts()`, walks `_AEI`, uses `acpi_gpiochip_alloc_event()` to request owned descriptors, lock GPIOs as IRQs, translate descriptors to IRQs, and queue events. Actual `request_threaded_irq()` calls may be deferred through the quirks file until late init.

Consumer lookup starts in `acpi_find_gpio()`. It tries ACPI `_DSD` property names, falls back to driver-provided `acpi_gpio_mapping`, and may fall back to plain `_CRS` resources if the device has no GPIO properties and no `con_id`. Resource walking resolves controller paths with `acpi_get_gpiod()`, gathers pin flags, updates requested `gpiod_flags`, lookup flags, and debounce configuration. `acpi_dev_gpio_irq_wake_get_by()` follows a similar search but filters for `GpioInt`, configures the line, maps it to an IRQ, and optionally reports wake capability.

Operation-region access flows through `acpi_gpio_adr_space_handler()`, which decodes the ACPI GPIO resource from ACPICA connection data, lazily requests descriptors for pins, caches them in `acpi_gpio_connection`, and services ACPI read/write requests with raw GPIO value operations.

## Dependencies
This file depends on ACPI core resource parsing, DMI-aware quirk hooks from `gpiolib-acpi-quirks.c`, GPIO descriptor/chip internals from `gpiolib.h`, IRQ APIs, pinctrl debounce configuration, and ACPI firmware-node helpers. It relies on GPIO chips exposing parent ACPI handles and `to_irq` support for event registration.

## Integration Points
It is the ACPI implementation behind the generic GPIO consumer firmware lookup path. GPIO chip registration/removal calls into `acpi_gpiochip_add()` and `acpi_gpiochip_remove()`, while consumer APIs use `acpi_find_gpio()` and `acpi_gpio_count()`. ACPI event handlers integrate with IRQ core and AML method execution. Driver-specific `_DSD` repair tables integrate through `acpi_dev_add_driver_gpios()`.

## Risks
Firmware correctness is a major risk: malformed `_DSD`, bad `_CRS` pin tables, incorrect polarity, or missing controller registrations can lead to `-EPROBE_DEFER`, wrong direction, wrong interrupt type, or silent lookup failure. `_AEI` event handling owns descriptors and locks GPIOs as IRQs, so teardown ordering must free IRQs, unlock pins, and release descriptors. Wake handling is platform-sensitive and intentionally filtered by quirk lists. The source snapshot also contains visible duplicated/malformed fragments around early edge-event triggering and one helper release function, which would be build risks if present in the compiled tree.

## Test/Build Signals
Useful build signals are `CONFIG_ACPI`, `CONFIG_GPIOLIB`, and successful compilation of the ACPI GPIO helper exports. Runtime signals include ACPI GPIO consumer probe deferral resolving after controller registration, `_AEI` methods firing on GPIO interrupts, operation-region AML accesses reading/writing expected pins, and no leaks or busy GPIOs after chip removal. IRQ wake behavior should be checked on systems using `GpioInt` wake resources and DMI ignore lists.
