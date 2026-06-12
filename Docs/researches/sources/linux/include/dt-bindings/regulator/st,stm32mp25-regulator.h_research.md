# Research: sources/linux/include/dt-bindings/regulator/st,stm32mp25-regulator.h

## Purpose
This header defines regulator binding constants: regulator IDs, modes, suspend states, or chip-specific selectors for `st,stm32mp25-regulator`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_REGULATOR_ST_STM32MP25_REGULATOR_H`.
- Includes: none.
- Public macro surface: 31 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `VOLTD` (31).
- Value shape: direct numeric assignments span `0` through `30`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `VOLTD_SCMI_VDDIO1`, `VOLTD_SCMI_VDDIO2`, `VOLTD_SCMI_VDDIO3`, `VOLTD_SCMI_VDDIO4`, `VOLTD_SCMI_VDDIO`, `VOLTD_SCMI_UCPD`, `VOLTD_SCMI_USB33`, `VOLTD_SCMI_ADC`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 31 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
Regulator nodes and drivers include this header to share chip-specific regulator IDs, modes, and state selectors. Driver descriptor arrays and property parsers must stay aligned with the macro values.

## Risks
Regulator IDs and modes may select physical rails or operating states. Value changes can bind consumers to the wrong regulator or request unsupported behavior. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `VOLTD_SCMI_VDDIO1`, `VOLTD_SCMI_VDDIO2`, `VOLTD_SCMI_VDDIO3`. Run `dtbs_check` for regulator nodes and confirm driver probe maps IDs/modes to the intended descriptors. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
