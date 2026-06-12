# Research: sources/linux/include/dt-bindings/regulator/qcom,rpmh-regulator.h

## Purpose
This header defines regulator binding constants: regulator IDs, modes, suspend states, or chip-specific selectors for `qcom,rpmh-regulator`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__QCOM_RPMH_REGULATOR_H`.
- Includes: none.
- Public macro surface: 4 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `RPMH` (4).
- Value shape: direct numeric assignments span `0` through `3`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `RPMH_REGULATOR_MODE_RET`, `RPMH_REGULATOR_MODE_LPM`, `RPMH_REGULATOR_MODE_AUTO`, `RPMH_REGULATOR_MODE_HPM`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 4 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
Regulator nodes and drivers include this header to share chip-specific regulator IDs, modes, and state selectors. Driver descriptor arrays and property parsers must stay aligned with the macro values.

## Risks
Regulator IDs and modes may select physical rails or operating states. Value changes can bind consumers to the wrong regulator or request unsupported behavior. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `RPMH_REGULATOR_MODE_RET`, `RPMH_REGULATOR_MODE_LPM`, `RPMH_REGULATOR_MODE_AUTO`. Run `dtbs_check` for regulator nodes and confirm driver probe maps IDs/modes to the intended descriptors. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
