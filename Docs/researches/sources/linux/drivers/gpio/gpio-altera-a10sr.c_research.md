# Research: sources/linux/drivers/gpio/gpio-altera-a10sr.c

## Purpose
This platform driver exposes GPIO-like controls from the Altera Arria10 System Resource Chip MFD. Inputs come from pushbutton/DIP-switch registers and outputs control LEDs.

## Important APIs/Data Structures
- `struct altr_a10sr_gpio` stores the `gpio_chip` and parent MFD regmap.
- `altr_a10sr_gc` is a template `gpio_chip` with get/set and direction callbacks.
- Register constants come from `<linux/mfd/altera-a10sr.h>`.

## Control Flow
`altr_a10sr_gpio_probe()` obtains the parent MFD data, copies the template chip, sets the parent device and regmap, and registers the GPIO chip. `get()` reads input state from the system resource chip; `set()` updates LED bits. Direction callbacks allow the fixed hardware split between inputs and outputs.

## Dependencies
The file depends on the Altera A10SR MFD core, regmap, platform devices, firmware matching, and gpiolib.

## Integration Points
It is selected by `CONFIG_GPIO_ALTERA_A10SR`, binds to `altr,a10sr-gpio`, and is registered as a platform driver created by the MFD parent.

## Risks
The GPIO lines are not homogeneous: some are inputs and some are LED outputs. Incorrect offset handling can write LED registers for non-output lines or reject valid lines. The driver assumes the parent regmap is already initialized.

## Test/Build Signals
Compile coverage validates MFD register definitions. Runtime probe should find parent data, register the GPIO chip, and allow input reads and LED output writes through the regmap.
