# Research: sources/linux/include/dt-bindings/iio/adi,ad5592r.h

## Purpose
This header supplies `iio adc channel, mode, and scale constants` for `ad5592r` so device-tree nodes can refer to ADC/IIO channels and configuration values by name instead of raw numbers.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_ADI_AD5592R_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 9 object-like constants and 0 function-like helper macros.
- Dominant macro families: `CH` (9).
- Numeric assignments: 9 constants parse as direct decimal/hex values, spanning `0` through `8`.
- Representative macros: `CH_MODE_UNUSED = 0`, `CH_MODE_ADC = 1`, `CH_MODE_DAC = 2`, `CH_MODE_DAC_AND_ADC = 3`, `CH_MODE_GPIO = 8`, `CH_OFFSTATE_PULLDOWN = 0`, `CH_OFFSTATE_OUT_LOW = 1`, `CH_OFFSTATE_OUT_HIGH = 2`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
IIO provider or consumer device-tree nodes use these constants to name ADC channels, mux selections, scan modes, ranges, thermocouple types, or conversion options. Matching IIO drivers rely on the same numeric IDs when building channel tables and parsing firmware properties.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Channel IDs often encode hardware mux or PMIC channel numbers; mismatches can report the wrong voltage, current, temperature, or analog input.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For IIO ADC bindings, `dtbs_check` should validate channel properties and a driver probe test should map the named channel to the expected hardware index. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
