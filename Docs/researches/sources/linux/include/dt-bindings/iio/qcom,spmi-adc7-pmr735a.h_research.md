# Research: sources/linux/include/dt-bindings/iio/qcom,spmi-adc7-pmr735a.h

## Purpose
This header supplies `iio adc channel, mode, and scale constants` for `spmi-adc7-pmr735a` so device-tree nodes can refer to ADC/IIO channels and configuration values by name instead of raw numbers.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_QCOM_SPMI_VADC_PMR735A_H`.
- Includes: `dt-bindings/iio/qcom,spmi-vadc.h`.
- Public macro surface: 11 object-like constants and 0 function-like helper macros.
- Dominant macro families: `PMR735A` (11).
- Numeric assignments: 1 constants parse as direct decimal/hex values, spanning `4` through `4`.
- Representative macros: `PMR735A_SID = 4`, `PMR735A_ADC7_REF_GND = (PMR735A_SID << 8 | ADC7_REF_GND)`, `PMR735A_ADC7_1P25VREF = (PMR735A_SID << 8 | ADC7_1P25VREF)`, `PMR735A_ADC7_VREF_VADC = (PMR735A_SID << 8 | ADC7_VREF_VADC)`, `PMR735A_ADC7_DIE_TEMP = (PMR735A_SID << 8 | ADC7_DIE_TEMP)`, `PMR735A_ADC7_GPIO1 = (PMR735A_SID << 8 | ADC7_GPIO1)`, `PMR735A_ADC7_GPIO2 = (PMR735A_SID << 8 | ADC7_GPIO2)`, `PMR735A_ADC7_GPIO3 = (PMR735A_SID << 8 | ADC7_GPIO3)`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The direct dependency set is deliberately small: `dt-bindings/iio/qcom,spmi-vadc.h`. Those includes provide shared flag or event definitions that this binding reuses, while all other constants in this file are local macro definitions.

## Integration points
IIO provider or consumer device-tree nodes use these constants to name ADC channels, mux selections, scan modes, ranges, thermocouple types, or conversion options. Matching IIO drivers rely on the same numeric IDs when building channel tables and parsing firmware properties.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Channel IDs often encode hardware mux or PMIC channel numbers; mismatches can report the wrong voltage, current, temperature, or analog input.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. Build signals should also confirm that the referenced include path(s) resolve in the kernel UAPI/dt-bindings include search path. For IIO ADC bindings, `dtbs_check` should validate channel properties and a driver probe test should map the named channel to the expected hardware index. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
