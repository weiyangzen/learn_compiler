# Research: sources/linux/include/dt-bindings/pinctrl/rzg2l-pinctrl.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `rzg2l-pinctrl`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_RZG2L_PINCTRL_H`.
- Includes: none.
- Public macro surface: 1 object-like constants and 2 function-like helper macros.
- Helper macros: `RZG2L_PORT_PINMUX(b, p, f)`, `RZG2L_GPIO(port, pin)`.
- Dominant macro families: `RZG2L` (3).
- Value shape: direct numeric assignments span `8` through `8`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `RZG2L_PINS_PER_PORT`, `RZG2L_PORT_PINMUX`, `RZG2L_GPIO`.

## Control flow
There is no runtime control flow. Function-like macros such as `RZG2L_PORT_PINMUX()`, `RZG2L_GPIO()` are expanded by the preprocessor into integer expressions; provider drivers later decode those packed values.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `rzg2l-pinctrl` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Helper macro edits would change encoded cells for every DTS that uses them. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `RZG2L_PINS_PER_PORT`, `RZG2L_PORT_PINMUX`, `RZG2L_GPIO`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
