# Research: sources/linux/include/dt-bindings/regulator/samsung,s2mpg10-regulator.h

## Purpose
This header defines regulator binding constants: regulator IDs, modes, suspend states, or chip-specific selectors for `samsung,s2mpg10-regulator`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_REGULATOR_SAMSUNG_S2MPG10_H`.
- Includes: none.
- Public macro surface: 22 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `S2MPG10` (13), `S2MPG11` (9).
- Value shape: no direct numeric-only assignments were parsed; string constants: 0; alias constants: 0; expression constants: 22.
- Representative macros: `S2MPG10_EXTCTRL_PWREN`, `S2MPG10_EXTCTRL_PWREN_MIF`, `S2MPG10_EXTCTRL_AP_ACTIVE_N`, `S2MPG10_EXTCTRL_CPUCL1_EN`, `S2MPG10_EXTCTRL_CPUCL1_EN2`, `S2MPG10_EXTCTRL_CPUCL2_EN`, `S2MPG10_EXTCTRL_CPUCL2_EN2`, `S2MPG10_EXTCTRL_TPU_EN`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 22 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
Regulator nodes and drivers include this header to share chip-specific regulator IDs, modes, and state selectors. Driver descriptor arrays and property parsers must stay aligned with the macro values.

## Risks
Regulator IDs and modes may select physical rails or operating states. Value changes can bind consumers to the wrong regulator or request unsupported behavior. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `S2MPG10_EXTCTRL_PWREN`, `S2MPG10_EXTCTRL_PWREN_MIF`, `S2MPG10_EXTCTRL_AP_ACTIVE_N`. Run `dtbs_check` for regulator nodes and confirm driver probe maps IDs/modes to the intended descriptors. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
