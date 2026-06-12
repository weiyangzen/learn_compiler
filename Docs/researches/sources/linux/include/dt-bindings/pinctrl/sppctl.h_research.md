# Research: sources/linux/include/dt-bindings/pinctrl/sppctl.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `sppctl`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_PINCTRL_SPPCTL_H__`.
- Includes: none.
- Public macro surface: 10 object-like constants and 1 function-like helper macros.
- Helper macros: `SPPCTL_IOPAD(pin, typ, fun, flg)`.
- Dominant macro families: `SPPCTL` (9), `IOP` (2).
- Value shape: no direct numeric-only assignments were parsed; string constants: 0; alias constants: 0; expression constants: 10.
- Representative macros: `IOP_G_MASTE`, `IOP_G_FIRST`, `SPPCTL_PCTL_G_PMUX`, `SPPCTL_PCTL_G_GPIO`, `SPPCTL_PCTL_G_IOPP`, `SPPCTL_PCTL_L_OUT`, `SPPCTL_PCTL_L_OU1`, `SPPCTL_PCTL_L_INV`.

## Control flow
There is no runtime control flow. Function-like macros such as `SPPCTL_IOPAD()` are expanded by the preprocessor into integer expressions; provider drivers later decode those packed values.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `sppctl` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Helper macro edits would change encoded cells for every DTS that uses them. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `IOP_G_MASTE`, `IOP_G_FIRST`, `SPPCTL_PCTL_G_PMUX`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
