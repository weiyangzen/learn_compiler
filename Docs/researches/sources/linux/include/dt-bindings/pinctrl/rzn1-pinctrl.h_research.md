# Research: sources/linux/include/dt-bindings/pinctrl/rzn1-pinctrl.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `rzn1-pinctrl`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_RZN1_PINCTRL_H`.
- Includes: none.
- Public macro surface: 107 object-like constants and 1 function-like helper macros.
- Helper macros: `RZN1_PINMUX(_gpio, _func)`.
- Dominant macro families: `RZN1` (108).
- Value shape: direct numeric assignments span `0` through `9`; string constants: 0; alias constants: 0; expression constants: 97.
- Representative macros: `RZN1_PINMUX`, `RZN1_FUNC_HIGHZ`, `RZN1_FUNC_0L`, `RZN1_FUNC_CLK_ETH_MII_RGMII_RMII`, `RZN1_FUNC_CLK_ETH_NAND`, `RZN1_FUNC_QSPI`, `RZN1_FUNC_SDIO`, `RZN1_FUNC_LCD`.

## Control flow
There is no runtime control flow. Function-like macros such as `RZN1_PINMUX()` are expanded by the preprocessor into integer expressions; provider drivers later decode those packed values.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `rzn1-pinctrl` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Helper macro edits would change encoded cells for every DTS that uses them. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `RZN1_PINMUX`, `RZN1_FUNC_HIGHZ`, `RZN1_FUNC_0L`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
