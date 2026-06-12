# Research: sources/linux/drivers/gpio/Makefile

## Purpose
This Makefile is the build manifest for the Linux GPIO subsystem directory. It selects core gpiolib objects, optional GPIO framework integrations, and a large alphabetized set of individual GPIO controller and expander drivers based on Kconfig symbols.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += ...` maps enabled Kconfig options to built-in objects or modules.
- `ccflags-$(CONFIG_DEBUG_GPIO) += -DDEBUG` enables local debug compilation when GPIO debug support is configured.
- Composite object variables such as `gpiolib-acpi-y` and `gpio-generic-$(CONFIG_GPIO_GENERIC)` group multiple translation units behind a single build target.

## Control Flow
There is no runtime control flow. Kbuild evaluates the variables during kernel configuration and compilation, then compiles and links only the objects whose `CONFIG_*` conditions are enabled.

## Dependencies
The file depends on Kbuild semantics and on matching Kconfig symbols from the GPIO subsystem. Driver entries depend on source files in the same directory and on core gpiolib support selected elsewhere.

## Integration Points
This is the integration point between GPIO Kconfig selections and C driver objects. It also wires core support such as `gpiolib.o`, OF/ACPI helpers, sysfs, cdev support, regmap GPIO, and generic MMIO GPIO helpers into the final kernel or modules.

## Risks
An incorrect object mapping can silently omit a driver, build the wrong module, or break dependency ordering for composite objects. The list is intended to stay alphabetized, so local additions can cause maintainability drift.

## Test/Build Signals
Build signals are Kbuild errors for missing objects, duplicate symbols, or unresolved references when corresponding `CONFIG_GPIO_*` symbols are enabled. `make drivers/gpio/` or an allmodconfig-style build exercises broad coverage.
