# Research: sources/linux/include/dt-bindings/iio/qcom,spmi-vadc.h

## Purpose
This header supplies `iio adc channel, mode, and scale constants` for `spmi-vadc` so device-tree nodes can refer to ADC/IIO channels and configuration values by name instead of raw numbers.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_QCOM_SPMI_VADC_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 256 object-like constants and 0 function-like helper macros.
- Dominant macro families: `ADC5` (98), `VADC` (94), `ADC7` (64).
- Numeric assignments: 256 constants parse as direct decimal/hex values, spanning `0` through `255`.
- Representative macros: `VADC_USBIN = 0x00`, `VADC_DCIN = 0x01`, `VADC_VCHG_SNS = 0x02`, `VADC_SPARE1_03 = 0x03`, `VADC_USB_ID_MV = 0x04`, `VADC_VCOIN = 0x05`, `VADC_VBAT_SNS = 0x06`, `VADC_VSYS = 0x07`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
IIO provider or consumer device-tree nodes use these constants to name ADC channels, mux selections, scan modes, ranges, thermocouple types, or conversion options. Matching IIO drivers rely on the same numeric IDs when building channel tables and parsing firmware properties.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Channel IDs often encode hardware mux or PMIC channel numbers; mismatches can report the wrong voltage, current, temperature, or analog input. The large macro count increases review risk; automated checks for duplicate values within each expected namespace are useful before changing it.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For IIO ADC bindings, `dtbs_check` should validate channel properties and a driver probe test should map the named channel to the expected hardware index. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
