# Research: sources/linux/include/linux/gpio/consumer.h

## Purpose
This header defines the descriptor-based GPIO consumer API. It is the modern interface for drivers to acquire GPIO lines, configure direction and electrical behavior, read/write logical or raw values, manage arrays, map to IRQs, integrate with firmware nodes, and optionally export lines.

## Important APIs/Data Structures
Key structures are `struct gpio_descs`, `struct acpi_gpio_params`, and `struct acpi_gpio_mapping`. `enum gpiod_flags` defines acquisition-time direction and initial output modes, including open-drain variants. APIs include `gpiod_get*()`, optional and indexed variants, array acquisition, devm-managed acquisition and release, direction helpers, logical/raw value helpers for atomic and sleeping contexts, array value helpers, config/debounce/active-low helpers, IRQ mapping, consumer naming, sharing checks, GPIO number conversion, fwnode GPIO acquisition, hardware timestamping, ACPI mapping helpers, sysfs export helpers, and `gpiod_multi_set_value_cansleep()`.

## Control Flow
Consumers acquire one or more descriptors from device or fwnode context, optionally setting direction and output value. They then use non-sleeping or cansleep value APIs depending on controller constraints. Managed descriptors are released automatically with the device, while unmanaged descriptors require `gpiod_put()` or `gpiod_put_array()`. Optional acquisition returns NULL for absent GPIOs, while required acquisition returns error pointers.

## Dependencies
The header depends on bit helpers, error-pointer helpers, type declarations, local GPIO direction definitions, ACPI and firmware-node forward declarations, and `CONFIG_GPIOLIB`, `CONFIG_HTE`, `CONFIG_ACPI`, and `CONFIG_GPIO_SYSFS` feature gates.

## Integration Points
Most GPIO-consuming drivers use this header. It integrates with firmware property lookup, ACPI GPIO mapping tables, IRQ consumers, hardware timestamp engines, sysfs GPIO export compatibility, and legacy numeric conversion when needed.

## Risks
Callers must distinguish logical value APIs from raw value APIs, and atomic-context APIs from cansleep APIs. Optional getters returning NULL are different from required getters returning `ERR_PTR()`. When gpiolib is disabled, many stubs warn on non-NULL descriptors and return `-ENOSYS`, NULL, false, or zero, which can hide missing Kconfig dependencies if not checked.

## Test/Build Signals
Build signals include gpiolib enabled and disabled, ACPI mapping support, HTE support, and GPIO sysfs support. Runtime signals include descriptor acquisition by name/index, correct active-low behavior, array bitmap I/O, debounce/config operations, IRQ mapping, optional GPIO absence handling, managed cleanup, and expected stub failures when the GPIO library is unavailable.
