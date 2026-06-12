# Research: sources/linux/include/linux/mfd/bq257xx.h

## Purpose
This header provides register and bitfield definitions for TI BQ257XX charger devices, currently using BQ25703-prefixed constants, plus the shared charger device state.

## Important APIs/data structures
- Register constants cover charge options, charge current/voltage, OTG voltage/current, input voltage/current, minimum system voltage, charger/prochot status, ADC result registers, manufacturer/device ID, and ADC options.
- Masks and scale constants define watchdog settings, charge current limits, battery regulation voltage, OTG voltage/current, minimum VSYS, status/fault bits, input current DPM, ADC current/voltage conversions, ADC channel enables, and OTG enable.
- `struct bq257xx_device` stores the I2C client and regmap.

## Control flow
The header contains no functions. Driver flow is regmap-based: probe creates `struct bq257xx_device`, charger/power-supply code reads status and ADC registers, and programming functions apply masks and step/min/max constants to convert Linux power-supply values into register fields.

## Dependencies
The file uses `BIT()`, `GENMASK()`, `struct i2c_client`, and `struct regmap` but does not include the relevant headers itself. Consumers must include Linux bitops, I2C, and regmap definitions.

## Integration points
Power-supply and charger drivers use these constants for charge/OTG configuration and ADC reporting. Regmap configuration must support the BQ25703 register width/spacing, including 16-bit register fields at even addresses.

## Risks
The header lacks an include guard, so repeated inclusion could cause redefinition of `struct bq257xx_device` in some compile paths. It also lacks direct includes for the types/macros it uses. Unit conversions are encoded as constants; mistakes in applying masks/shifts will expose incorrect current or voltage limits to userspace.

## Test/build signals
Compile the BQ257XX charger driver with warnings enabled and include-order variations. Runtime signals include manufacturer/device ID reads, watchdog disable/programming, charge and OTG limit round trips, ADC channel enable/start behavior, and status/fault bit reporting through the power-supply interface.
