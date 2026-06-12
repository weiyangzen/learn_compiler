# Research: sources/linux/drivers/gpio/gpio-palmas.c

## Purpose
This driver exposes GPIOs on TI Palmas-family PMICs, including 8-line Palmas/TPS65913/TPS65914 variants and the 16-line TPS80036 variant.

## Important APIs/Data Structures
`struct palmas_gpio` wraps a `gpio_chip` and parent `struct palmas`. `struct palmas_device_data` supplies `ngpio`. GPIO operations use parent MFD helpers `palmas_read()`, `palmas_write()`, and `palmas_update_bits()` against `PALMAS_GPIO_BASE`.

## Control Flow
Probe gets the parent MFD state, selects match data, allocates the GPIO wrapper, initializes can-sleep GPIO callbacks, applies an optional legacy `gpio_base`, and registers the gpiochip. Value reads first inspect the direction register to decide whether to read data-out or data-in. Direction output writes the requested value before setting the direction bit.

## Dependencies
The driver depends on the Palmas MFD core, platform device registration from the parent MFD, OF match data, and Linux GPIO core.

## Integration Points
It maps GPIO interrupts through `palmas_irq_get_virq()` using `PALMAS_GPIO_0_IRQ + offset`. Compatible strings include `ti,palmas-gpio`, `ti,tps65913-gpio`, `ti,tps65914-gpio`, and `ti,tps80036-gpio`.

## Risks
All operations sleep through PMIC bus access, so `can_sleep` is correctly true. The 16-line path splits offsets into two register banks; mistakes around `offset %= 8` would affect upper GPIOs. Probe assumes a valid parent `struct palmas` is already bound.

## Test/Build Signals
Build requires the Palmas MFD headers and GPIO support. Runtime validation should cover both 8- and 16-GPIO variants, upper-bank direction/value access, `to_irq` mappings, and absence of register read/update failure logs.
