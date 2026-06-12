# Research: sources/linux/include/dt-bindings/pinctrl/pinctrl-starfive-jh7100.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `pinctrl-starfive-jh7100`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_PINCTRL_STARFIVE_JH7100_H__`.
- Includes: none.
- Public macro surface: 241 object-like constants and 3 function-like helper macros.
- Helper macros: `PAD_GPIO(x)`, `PAD_FUNC_SHARE(x)`, `GPIOMUX(n, dout, doen, din)`.
- Dominant macro families: `GPO` (163), `GPI` (76), `PAD` (4), `GPIOMUX` (1).
- Value shape: direct numeric assignments span `0` through `2147483648`; string constants: 0; alias constants: 0; expression constants: 26.
- Representative macros: `PAD_GPIO_OFFSET`, `PAD_FUNC_SHARE_OFFSET`, `PAD_GPIO`, `PAD_FUNC_SHARE`, `GPIOMUX`, `GPO_REVERSE`, `GPO_LOW`, `GPO_HIGH`.

## Control flow
There is no runtime control flow. Function-like macros such as `PAD_GPIO()`, `PAD_FUNC_SHARE()`, `GPIOMUX()` are expanded by the preprocessor into integer expressions; provider drivers later decode those packed values.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `pinctrl-starfive-jh7100` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Helper macro edits would change encoded cells for every DTS that uses them. Duplicate direct numeric values appear in 75 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `PAD_GPIO_OFFSET`, `PAD_FUNC_SHARE_OFFSET`, `PAD_GPIO`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
