# Research: sources/linux/drivers/gpio/gpio-rc5t583.c

## Purpose
This driver exposes GPIOs on the Ricoh RC5T583 PMIC through the parent MFD register helpers, including GPIO-to-IRQ mapping into the parent interrupt range.

## Important APIs/Data Structures
`struct rc5t583_gpio` wraps a `gpio_chip` and parent `struct rc5t583`. GPIO operations use `rc5t583_read()`, `rc5t583_set_bits()`, and `rc5t583_clear_bits()` on registers such as `RC5T583_GPIO_MON_IOIN`, `RC5T583_GPIO_IOOUT`, `RC5T583_GPIO_IOSEL`, and `RC5T583_GPIO_PGSEL`.

## Control Flow
Probe obtains the parent MFD state and optional platform data, allocates state, initializes can-sleep GPIO callbacks, applies optional legacy GPIO base, and registers the gpiochip. Direction input clears IOSEL then clears PGSEL to select GPIO mode. Direction output writes the output value, sets IOSEL, then clears PGSEL. Free sets PGSEL, releasing the pin from GPIO mode.

## Dependencies
The driver depends on the RC5T583 MFD core, platform device registration from that core, GPIO support, and legacy platform data when fixed GPIO base is needed.

## Integration Points
`to_irq` maps offsets below `RC5T583_MAX_GPIO` to `rc5t583->irq_base + RC5T583_IRQ_GPIO0 + offset`. The platform driver name is `rc5t583-gpio` and it registers at `subsys_initcall()`.

## Risks
All operations may sleep through parent PMIC I/O, and `can_sleep` is set true. Freeing a GPIO changes PGSEL and can hand the pin back to alternate PMIC function. There is no OF match table in this file; it relies on the MFD child device.

## Test/Build Signals
Build requires RC5T583 MFD headers and GPIO support. Runtime validation should cover direction/value operations, pin release behavior, IRQ number translation, optional platform `gpio_base`, and parent register access errors.
