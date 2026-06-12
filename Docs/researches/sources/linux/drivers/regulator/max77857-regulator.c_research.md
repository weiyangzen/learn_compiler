# Research: sources/linux/drivers/regulator/max77857-regulator.c

## Purpose
This I2C driver supports MAX77857/MAX77859/MAX77859A buck-boost converters, registering one regulator with chip-specific voltage range calculation, mode control, error flags, ramp rates, switch-frequency configuration, and current-limit support for MAX77859 variants.

## Important APIs/data structures
`enum max77857_id` distinguishes device variants. `max77857_regulator_desc` is mutated during probe for the matched chip. `max77857_lin_ranges[]` and `max77859_lin_ranges[]` describe base voltage ranges; `max77857_calc_range()` adjusts range limits from feedback resistor properties `adi,rtop-ohms` and `adi,rbot-ohms`. Ops tables differ for MAX77857, MAX77859, and MAX77859A.

## Control flow
`max77857_probe()` initializes regmap, reads optional `adi,switch-frequency-hz`, selects the matching chip ID, configures frequency bits where supported, calculates descriptor ranges, picks the correct ops/ramp table, and registers the regulator. Runtime ops read interrupt source bits for status/error flags, toggle FPWM mode bits, bulk-read/write the MAX77859 voltage selector, and program current limit.

## Dependencies
The file depends on I2C, regmap, device property APIs, regulator helpers, and bitfield helpers. Volatile register handling varies by variant because interrupt source addresses differ.

## Integration points
OF compatibles and I2C IDs cover `max77857`, `max77859`, and `max77859a`. Board DT can tune output feedback scaling and switch frequency; consumers use regulator APIs for voltage, mode, current limit, ramp delay, status, and error flags.

## Risks
The global descriptor is modified at probe time, so multiple devices of different variants would require careful review for shared mutable state. Feedback resistor defaults or invalid values directly affect exposed voltage ranges. MAX77859 voltage selectors span two registers, making endian/bit-mask behavior a key test point.

## Test/build signals
Build with I2C/regmap/regulator/property support. Runtime checks include correct compatible-to-ops selection, nonzero calculated voltage range, mode bit toggling, current-limit round trips on MAX77859, and error flags from interrupt-source bits.
