# Research: sources/linux/include/dt-bindings/pinctrl/pinctrl-sg2044.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `pinctrl-sg2044`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_PINCTRL_SG2044_H`.
- Includes: none.
- Public macro surface: 207 object-like constants and 1 function-like helper macros.
- Helper macros: `PINMUX(pin, mux)`.
- Dominant macro families: `PIN` (207), `PINMUX` (1).
- Value shape: direct numeric assignments span `0` through `206`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `PINMUX`, `PIN_IIC0_SMBSUS_IN`, `PIN_IIC0_SMBSUS_OUT`, `PIN_IIC0_SMBALERT`, `PIN_IIC1_SMBSUS_IN`, `PIN_IIC1_SMBSUS_OUT`, `PIN_IIC1_SMBALERT`, `PIN_IIC2_SMBSUS_IN`.

## Control flow
There is no runtime control flow. Function-like macros such as `PINMUX()` are expanded by the preprocessor into integer expressions; provider drivers later decode those packed values.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `pinctrl-sg2044` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Helper macro edits would change encoded cells for every DTS that uses them. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `PINMUX`, `PIN_IIC0_SMBSUS_IN`, `PIN_IIC0_SMBSUS_OUT`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
