# Research: sources/linux/include/dt-bindings/pinctrl/stm32-pinfunc.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `stm32-pinfunc`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_STM32_PINFUNC_H`.
- Includes: none.
- Public macro surface: 26 object-like constants and 2 function-like helper macros.
- Helper macros: `PIN_NO(port, line)`, `STM32_PINMUX(port, line, mode)`.
- Dominant macro families: `STM32MP` (7), `GPIO` (1), `AF0` (1), `AF1` (1), `AF2` (1), `AF3` (1).
- Value shape: direct numeric assignments span `0` through `2048`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `GPIO`, `AF0`, `AF1`, `AF2`, `AF3`, `AF4`, `AF5`, `AF6`.

## Control flow
There is no runtime control flow. Function-like macros such as `PIN_NO()`, `STM32_PINMUX()` are expanded by the preprocessor into integer expressions; provider drivers later decode those packed values.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `stm32-pinfunc` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Helper macro edits would change encoded cells for every DTS that uses them. Duplicate direct numeric values appear in 4 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `GPIO`, `AF0`, `AF1`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
