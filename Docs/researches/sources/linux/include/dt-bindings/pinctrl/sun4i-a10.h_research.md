# Research: sources/linux/include/dt-bindings/pinctrl/sun4i-a10.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `sun4i-a10`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_PINCTRL_SUN4I_A10_H_`.
- Includes: none.
- Public macro surface: 7 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `SUN4I` (7).
- Value shape: direct numeric assignments span `0` through `3`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `SUN4I_PINCTRL_10_MA`, `SUN4I_PINCTRL_20_MA`, `SUN4I_PINCTRL_30_MA`, `SUN4I_PINCTRL_40_MA`, `SUN4I_PINCTRL_NO_PULL`, `SUN4I_PINCTRL_PULL_UP`, `SUN4I_PINCTRL_PULL_DOWN`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 7 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `sun4i-a10` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Duplicate direct numeric values appear in 3 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `SUN4I_PINCTRL_10_MA`, `SUN4I_PINCTRL_20_MA`, `SUN4I_PINCTRL_30_MA`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
