# Research: sources/linux/include/dt-bindings/iio/adc/fsl-imx25-gcq.h

## Purpose
This header supplies `iio adc channel, mode, and scale constants` for `fsl-imx25-gcq` so device-tree nodes can refer to ADC/IIO channels and configuration values by name instead of raw numbers.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_IIO_ADC_FS_IMX25_GCQ_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 8 object-like constants and 0 function-like helper macros.
- Dominant macro families: `MX25` (8).
- Numeric assignments: 8 constants parse as direct decimal/hex values, spanning `0` through `3`.
- Representative macros: `MX25_ADC_REFP_YP = 0 /* YP voltage reference */`, `MX25_ADC_REFP_XP = 1 /* XP voltage reference */`, `MX25_ADC_REFP_EXT = 2 /* External voltage reference */`, `MX25_ADC_REFP_INT = 3 /* Internal voltage reference */`, `MX25_ADC_REFN_XN = 0 /* XN ground reference */`, `MX25_ADC_REFN_YN = 1 /* YN ground reference */`, `MX25_ADC_REFN_NGND = 2 /* Internal ground reference */`, `MX25_ADC_REFN_NGND2 = 3 /* External ground reference */`.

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
