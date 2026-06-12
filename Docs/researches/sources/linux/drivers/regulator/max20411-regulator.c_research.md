# Research: sources/linux/drivers/regulator/max20411-regulator.c

## Purpose
This I2C driver registers the MAX20411 single step-down converter as one voltage regulator with selectable output voltage and ramp-rate-aware enable timing.

## Important APIs/data structures
`struct max20411` stores device, OF node, copied regulator descriptor, rdev, and regmap. `max20411_desc` defines a linear voltage range using selector 41 through 165 for 0.5 V to 1.275 V, VID register `0x7`, and slew register `0x6`. `max20411_slew_rates[]` maps hardware slew selector values to uV/us rates.

## Control flow
`max20411_probe()` allocates private data, initializes an 8-bit regmap, copies the static descriptor, gets regulator init data from the device node, acquires an `enable` GPIO, and registers the regulator. `max20411_enable_time()` reads the current voltage selector and slew-rate selector, converts both to voltage/rate, and returns the rounded startup time.

## Dependencies
The file depends on I2C, regmap, GPIO descriptors, OF regulator helpers, and the regulator core's linear voltage helpers. It includes `linux/bitfield.h` for extracting slew-rate fields.

## Integration points
The driver binds to OF compatible `maxim,max20411` and I2C ID `max20411`. The regulator supply name is `vin`; board integration is expected to provide regulator constraints and the `enable` GPIO.

## Risks
Probe returns `-ENODATA` when no regulator init data is found, which makes DT constraints mandatory. The GPIO is acquired with plain `gpiod_get()` rather than a devm helper, so lifecycle assumptions depend on the regulator core handling `ena_gpiod` after registration.

## Test/build signals
Build with I2C, GPIO, regmap, and regulator framework enabled. Useful runtime checks are successful regmap initialization, successful GPIO acquisition, and sensible enable-time values after changing the slew register.
