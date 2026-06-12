# Research: sources/linux/include/dt-bindings/iio/addac/adi,ad74413r.h

## Purpose
This header supplies `iio addac channel/function constants` for `ad74413r` so device-tree nodes can refer to ADC/IIO channels and configuration values by name instead of raw numbers.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_ADI_AD74413R_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 13 object-like constants and 0 function-like helper macros.
- Dominant macro families: `CH` (13).
- Numeric assignments: 11 constants parse as direct decimal/hex values, spanning `0` through `10`.
- Representative macros: `CH_FUNC_HIGH_IMPEDANCE = 0x0`, `CH_FUNC_VOLTAGE_OUTPUT = 0x1`, `CH_FUNC_CURRENT_OUTPUT = 0x2`, `CH_FUNC_VOLTAGE_INPUT = 0x3`, `CH_FUNC_CURRENT_INPUT_EXT_POWER = 0x4`, `CH_FUNC_CURRENT_INPUT_LOOP_POWER = 0x5`, `CH_FUNC_RESISTANCE_INPUT = 0x6`, `CH_FUNC_DIGITAL_INPUT_LOGIC = 0x7`.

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
