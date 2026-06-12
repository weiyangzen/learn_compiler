# Research: sources/linux/include/dt-bindings/iio/qcom,spmi-adc7-pmk8350.h

## Purpose
This header supplies `iio adc channel, mode, and scale constants` for `spmi-adc7-pmk8350` so device-tree nodes can refer to ADC/IIO channels and configuration values by name instead of raw numbers.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_QCOM_SPMI_VADC_PMK8350_H`.
- Includes: `dt-bindings/iio/qcom,spmi-vadc.h`.
- Public macro surface: 25 object-like constants and 0 function-like helper macros.
- Dominant macro families: `PMK8350` (25).
- Numeric assignments: 1 constants parse as direct decimal/hex values, spanning `0` through `0`.
- Representative macros: `PMK8350_SID = 0`, `PMK8350_ADC7_REF_GND = (PMK8350_SID << 8 | ADC7_REF_GND)`, `PMK8350_ADC7_1P25VREF = (PMK8350_SID << 8 | ADC7_1P25VREF)`, `PMK8350_ADC7_VREF_VADC = (PMK8350_SID << 8 | ADC7_VREF_VADC)`, `PMK8350_ADC7_DIE_TEMP = (PMK8350_SID << 8 | ADC7_DIE_TEMP)`, `PMK8350_ADC7_AMUX_THM1 = (PMK8350_SID << 8 | ADC7_AMUX_THM1)`, `PMK8350_ADC7_AMUX_THM2 = (PMK8350_SID << 8 | ADC7_AMUX_THM2)`, `PMK8350_ADC7_AMUX_THM3 = (PMK8350_SID << 8 | ADC7_AMUX_THM3)`.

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
