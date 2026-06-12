# Research: sources/linux/drivers/gpio/gpio-max77650.c

## Purpose
This driver exposes the single GPIO on MAX77650/MAX77651 charger and power-supply MFD devices. It supports input/output direction, value access, drive mode, debounce enable, and mapping the GPIO to the parent GPI IRQ.

## Important APIs/Data Structures
`struct max77650_gpio_chip` stores the parent regmap, gpiochip, and IRQ number. Register masks define direction, input value, drive mode, output value, and debounce bits in `MAX77650_REG_CNFG_GPIO`. GPIO callbacks implement direction, get/set, pinconf, and `to_irq`.

## Control Flow
Probe obtains the parent I2C client and regmap, retrieves the named `GPI` IRQ, fills a one-line sleeping gpiochip, and registers it. Direction output writes direction and output value in one update; direction input sets the direction bit. `to_irq` returns the stored parent IRQ for offset 0.

## Dependencies
It depends on the MAX77650 MFD regmap, I2C parent identity for naming, platform IRQ lookup by name, pinconf constants, and gpiolib.

## Integration Points
The platform driver name and alias are `max77650-gpio`. It is an MFD child of the MAX77650/77651 device and uses the parent interrupt resource named `GPI`.

## Risks
There is only one GPIO, so the callbacks ignore offset beyond relying on gpiolib bounds checking. `get_direction` returns raw direction bit semantics, which match gpiolib constants only because input is bit 0 and output is zero. Debounce pinconf only enables debounce and does not expose a duration.

## Test/Build Signals
Build signals include MFD header availability and platform-driver registration. Runtime checks should cover regmap presence failure, named IRQ lookup, input/output transitions, output value updates, input value reads, drive mode configuration, debounce enable, and `to_irq` mapping.
