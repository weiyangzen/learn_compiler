# Research: sources/linux/drivers/gpio/gpio-fxl6408.c

## Purpose
I2C gpio-regmap driver for the Fairchild/Toradex FXL6408 8-bit GPIO expander.

## Important APIs and Data Structures
The driver defines a constrained `regmap_config` with readable, writable, and volatile access tables plus maple cache. `gpio_regmap_config` maps input status, output, and direction registers. `fxl6408_identify()` validates manufacturer bits from `DEVICE_ID`.

## Control Flow
Probe initializes the I2C regmap, verifies the device ID manufacturer field, stores the regmap as client data, disables output High-Z by writing zero to `OUTPUT_HIGH_Z`, and registers the gpio-regmap provider. Resume marks the cache dirty and syncs it.

## Dependencies
Depends on I2C, regmap with cache support, gpio-regmap, and OF/I2C ID matching.

## Integration Points
OF compatible is `fcs,fxl6408`; I2C ID is `fxl6408`. GPIO behavior is supplied by gpio-regmap, with eight GPIOs per register.

## Risks
The access table excludes `INT_STS` from readable ranges despite defining it as max register, so this driver does not expose interrupt status. Outputs require High-Z disable to make output writes effective. Resume relies on regcache sync to restore cached state.

## Test and Build Signals
Build requires GPIO_REGMAP, I2C, and regmap cache support. Runtime validation should cover device-ID rejection, High-Z disable write, input/status reads through gpio-regmap, output/direction writes, and resume cache synchronization.
