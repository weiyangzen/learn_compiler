# Research: sources/linux/drivers/gpio/gpiolib-acpi.h

## Purpose
This header declares the ACPI-specific GPIO integration surface used by gpiolib and GPIO consumers. It also provides no-op or error-returning stubs when `CONFIG_ACPI` is disabled, letting common GPIO code compile without ACPI support.

## Important APIs/Data Structures
The header declares chip lifecycle hooks `acpi_gpiochip_add()` and `acpi_gpiochip_remove()`, event IRQ hooks `acpi_gpiochip_request_interrupts()` and `acpi_gpiochip_free_interrupts()`, lookup helpers `acpi_find_gpio()` and `acpi_gpio_count()`, deferred IRQ-list helpers, boot-edge-event control, and the ignore-list enum `acpi_gpio_ignore_list`.

## Control Flow
Callers include this header and invoke the ACPI hooks during GPIO chip registration, removal, interrupt setup, and firmware-node GPIO lookup. With ACPI enabled, calls are resolved to `gpiolib-acpi-core.c` and `gpiolib-acpi-quirks.c`; without ACPI, inline stubs preserve call sites while returning `-ENOENT`, `-ENODEV`, or no-op behavior.

## Dependencies
The header depends on basic kernel error/type definitions, GPIO consumer flags, and forward declarations for `struct gpio_chip`, `struct gpio_desc`, `struct gpio_device`, `struct fwnode_handle`, and `struct device`.

## Integration Points
It is the compile-time boundary between generic GPIO code and the ACPI backend. Generic lookup code can call `acpi_find_gpio()` without open-coding `#ifdef CONFIG_ACPI`, and chip registration can call lifecycle hooks unconditionally.

## Risks
Stub return values matter: callers must treat `-ENOENT` or `-ENODEV` as "no ACPI mapping" rather than fatal hardware failure. The declarations for deferred-list and quirk helpers are outside the `CONFIG_ACPI` block, so implementations must remain available in ACPI builds that use these hooks.

## Test/Build Signals
Builds should be checked with `CONFIG_ACPI=y` and `CONFIG_ACPI=n` to ensure both real declarations and stubs satisfy callers. Lookup behavior should degrade cleanly to other firmware backends when ACPI is disabled.
