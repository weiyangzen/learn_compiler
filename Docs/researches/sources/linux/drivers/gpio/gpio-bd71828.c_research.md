# Research: sources/linux/drivers/gpio/gpio-bd71828.c

## Purpose
This driver exposes GPIO pins on the ROHM BD71828 PMIC MFD. It supports output value control, input reads for the hall GPIO, direction reporting, and open-drain/push-pull configuration.

## Important APIs/Data Structures
- `struct bd71828_gpio` stores the GPIO chip and parent regmap.
- `GPIO_OUT_REG(offset)` maps GPIO offsets to PMIC control registers.
- `HALL_GPIO_OFFSET` identifies the special input-capable hall sensor GPIO.

## Control Flow
`bd71828_probe()` allocates state, initializes the GPIO chip with three lines, obtains the parent regmap, and registers the chip. `set()` updates output register bits. `get()` reads either the hall input status register or output state depending on offset. `set_config()` updates output mode bits, and `get_direction()` reports the hall line as input and others as output.

## Dependencies
The file depends on the BD71828 MFD regmap, platform devices, gpiolib, and GPIO pin configuration constants.

## Integration Points
It is selected by `CONFIG_GPIO_BD71828`, binds to platform alias `bd71828-gpio`, and is instantiated by the MFD parent.

## Risks
Line capabilities differ by offset, so treating all pins alike would expose invalid direction/value behavior. The driver needs the parent regmap; probe fails if the MFD did not register it. Output configuration is limited to modes represented by PMIC bits.

## Test/Build Signals
Build coverage checks BD71828 register definitions. Runtime signals include regmap lookup success, three GPIO lines registered, and correct hall input read behavior.
