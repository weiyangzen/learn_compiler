# Research: sources/linux/include/dt-bindings/pinctrl/pinctrl-zynq.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `pinctrl-zynq`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_PINCTRL_ZYNQ_H`.
- Includes: none.
- Public macro surface: 4 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `IO` (4).
- Value shape: direct numeric assignments span `1` through `4`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `IO_STANDARD_LVCMOS18`, `IO_STANDARD_LVCMOS25`, `IO_STANDARD_LVCMOS33`, `IO_STANDARD_HSTL`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 4 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `pinctrl-zynq` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `IO_STANDARD_LVCMOS18`, `IO_STANDARD_LVCMOS25`, `IO_STANDARD_LVCMOS33`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
