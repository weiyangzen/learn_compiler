# Research: sources/linux/drivers/gpio/gpio-bd9571mwv.c

## Purpose
This platform driver exposes the GPIO block in the ROHM BD9571MWV PMIC MFD. It provides basic direction, input, output, get, and set operations over the parent regmap.

## Important APIs/Data Structures
- `struct bd9571mwv_gpio` stores the GPIO chip and parent regmap.
- `template_chip` defines callback functions, GPIO count, and sleeping behavior.
- Register constants come from `<linux/mfd/bd9571mwv.h>`.

## Control Flow
`bd9571mwv_gpio_probe()` allocates state, copies the template chip, obtains the parent regmap with `dev_get_regmap()`, and registers the chip. Direction and value callbacks read or update PMIC direction, input, and output registers using one bit per GPIO offset.

## Dependencies
The driver depends on the BD9571MWV MFD core, regmap, platform device IDs, gpiolib, and ROHM generic/MFD headers.

## Integration Points
It is selected by `CONFIG_GPIO_BD9571MWV`, binds to `bd9571mwv-gpio`, and is instantiated as an MFD child platform device.

## Risks
The driver assumes the parent regmap exists and that GPIO register bits are one-to-one with gpiolib offsets. Direction-output first sets the output value and then direction, so ordering must avoid glitches. All operations can sleep through regmap.

## Test/Build Signals
Build coverage checks MFD register definitions. Runtime signals include parent regmap lookup, GPIO chip registration, and correct direction/value updates through regmap.
