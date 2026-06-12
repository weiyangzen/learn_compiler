# Research: sources/linux/drivers/gpio/gpio-tps65912.c

## Purpose
This platform child driver exposes five GPIOs on TI TPS65912 PMICs using the parent regmap.

## Important APIs/Data Structures
`struct tps65912_gpio` stores a gpiochip and parent `struct tps65912`. The template chip provides get_direction, direction_input, direction_output, get, and set. GPIO registers are addressed as `TPS65912_GPIO1 + offset`.

## Control Flow
Probe obtains parent driver data, allocates state, copies the template chip, assigns the parent device, and registers the gpiochip. Direction output first writes `GPIO_SET_MASK` according to the requested value, then sets `GPIO_CFG_MASK` for output mode. Direction input clears `GPIO_CFG_MASK`. Get reads `GPIO_STS_MASK`; set updates `GPIO_SET_MASK`.

## Dependencies
It depends on the TPS65912 MFD header, regmap, platform device IDs, and gpiolib.

## Integration Points
The driver binds to platform ID `tps65912-gpio` supplied by the parent PMIC MFD. It exposes a dynamic-base, sleepable gpiochip.

## Risks
The probe assigns `gpio->tps` with `dev_get_drvdata()` even after already storing `tps`, a harmless duplication but worth noticing. There is no explicit validation that parent driver data exists. All register operations are synchronous and can fail back to GPIO callers.

## Test/Build Signals
Build requires the TPS65912 MFD. Runtime tests should validate all five offsets, direction readback, initial output value sequencing, and regmap error propagation.
