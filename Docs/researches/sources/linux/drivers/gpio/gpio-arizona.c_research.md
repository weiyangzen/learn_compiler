# Research: sources/linux/drivers/gpio/gpio-arizona.c

## Purpose
This platform driver exposes GPIO pins on Wolfson/Cirrus Arizona MFD audio devices. It uses the parent regmap and runtime PM to manage GPIO direction and value access.

## Important APIs/Data Structures
- `struct arizona_gpio` stores the copied `gpio_chip` and parent `arizona` MFD pointer.
- `template_chip` defines standard callbacks and `can_sleep` behavior.
- Register definitions come from Arizona MFD headers for GPIO control and input state.

## Control Flow
`arizona_gpio_probe()` obtains the parent MFD data, sizes the chip according to device type, copies the template chip, sets parent metadata, and registers the chip. GPIO callbacks update function and direction bits in GPIO control registers. Reads use runtime PM around register access and may drop regcache state before reading volatile input state.

## Dependencies
The file depends on the Arizona MFD core, regmap, regcache, runtime PM, platform devices, and gpiolib.

## Integration Points
It is selected by `CONFIG_GPIO_ARIZONA`, binds to platform alias `arizona-gpio`, and is instantiated as an MFD child.

## Risks
Different Arizona variants have different GPIO counts. Runtime PM and regcache handling are important because input status can be stale if cached. Direction programming must preserve non-GPIO alternate-function bits where appropriate.

## Test/Build Signals
Compilation validates MFD register constants and PM APIs. Runtime probe should find parent data, register the expected line count, and read/write GPIO registers while the parent device is powered.
