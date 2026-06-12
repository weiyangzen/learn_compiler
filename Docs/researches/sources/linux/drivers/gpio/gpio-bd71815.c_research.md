# Research: sources/linux/drivers/gpio/gpio-bd71815.c

## Purpose
This platform driver exposes the GPO pins of the ROHM BD71815 PMIC MFD. It primarily provides output-only GPIO behavior, with optional exposure of a hidden second GPO.

## Important APIs/Data Structures
- `struct bd71815_gpio` stores the GPIO chip and parent PMIC regmap.
- `bd71815gpo_chip` is the template GPIO chip.
- Valid-mask logic uses `rohm,enable-hidden-gpo` and parent properties to decide whether one or two lines are usable.

## Control Flow
`gpo_bd71815_probe()` obtains the parent MFD device and regmap, copies the template chip, sets parent metadata, adjusts `ngpio` and valid-mask behavior based on firmware properties, and registers the chip. Get/set callbacks read and update the PMIC GPO register. `set_config()` supports electrical mode settings through PMIC register bits.

## Dependencies
The driver depends on the ROHM BD71815 MFD core, regmap, platform devices, firmware properties, IRQ header types for GPIO config constants, and gpiolib.

## Integration Points
It is selected by `CONFIG_GPIO_BD71815`, binds to platform alias `bd71815-gpo`, and uses the MFD parent as the firmware/regmap provider.

## Risks
The hidden GPO must only be exposed when firmware explicitly opts in. Direction reporting is fixed to output, so consumers expecting input support will fail. Electrical configuration must match PMIC-supported modes.

## Test/Build Signals
Build coverage validates ROHM MFD definitions and GPIO config APIs. Runtime signals include parent regmap availability and GPIO registration with the expected valid mask.
