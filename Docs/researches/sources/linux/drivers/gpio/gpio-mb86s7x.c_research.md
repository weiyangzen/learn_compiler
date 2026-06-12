# Research: sources/linux/drivers/gpio/gpio-mb86s7x.c

## Purpose
This driver exposes the 32 GPIO pins of Fujitsu MB86S7x/MB86S70-class controllers. It manages GPIO data, direction, and pin function registers and bridges GPIO lines to firmware-provided IRQs.

## Important APIs/Data Structures
`struct mb86s70_gpio_chip` contains a `struct gpio_chip`, mapped register base, and a spinlock. Register helper macros `PDR()`, `DDR()`, `PFR()`, and `OFFSET()` map line offsets to byte-wide fields spread across four 32-bit registers. GPIO callbacks include request/free pin mux handoff, direction input/output, get/set, and `to_irq`.

## Control Flow
`mb86s70_gpio_probe()` allocates state, maps the MMIO resource, enables an optional clock, configures a 32-line GPIO chip, and registers it with `gpiochip_add_data()`. Request clears the pin's function bit in `PFR()` to select GPIO; free sets the bit back. Direction output writes the desired data bit before setting `DDR()`, while direction input clears `DDR()`. `to_irq` walks platform IRQ resources until it finds an IRQ whose hardware number matches the GPIO offset. On remove, ACPI GPIO interrupts are freed before the chip is removed.

## Dependencies
The driver depends on platform MMIO resources, optional clock support, OF matching for `fujitsu,mb86s70-gpio`, optional ACPI matching for `SCX0007`, and `gpiolib-acpi` helpers for ACPI interrupt request/free. Register accesses are protected by a spinlock for read-modify-write operations.

## Integration Points
The GPIO chip is registered with dynamic base and label `dev_name(&pdev->dev)`. ACPI systems can call `acpi_gpiochip_request_interrupts()` after chip registration, and the driver's `to_irq` maps GPIO offsets to platform-provided IRQ descriptors by hardware IRQ value.

## Risks
`mb86s70_gpio_to_irq()` loops over platform IRQs until `platform_get_irq()` fails, so incorrect firmware IRQ descriptions can produce lookup failures. Register values are stored in `unsigned char` in some callbacks even though `readl()` returns 32 bits; this matches the low 8-bit-per-register hardware layout but would be fragile if future variants used wider active bits. Freeing a line actively restores peripheral function selection.

## Test/Build Signals
Compile with platform, OF or ACPI, clock, and gpiolib support. Runtime validation should confirm optional clock enable succeeds, GPIO request/free toggles pin function as expected, direction and value operations work for all four 8-pin banks, and ACPI/firmware IRQ mapping returns the expected Linux IRQ for each GPIO line.
