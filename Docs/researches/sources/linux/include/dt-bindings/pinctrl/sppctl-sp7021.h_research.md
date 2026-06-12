# Research: sources/linux/include/dt-bindings/pinctrl/sppctl-sp7021.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `sppctl-sp7021`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `__DT_BINDINGS_PINCTRL_SPPCTL_SP7021_H__`.
- Includes: `dt-bindings/pinctrl/sppctl.h`.
- Public macro surface: 154 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `MUXF` (122), `GROP` (32).
- Value shape: direct numeric assignments span `0` through `153`; string constants: 0; alias constants: 0; expression constants: 0.
- Representative macros: `MUXF_GPIO`, `MUXF_IOP`, `MUXF_L2SW_CLK_OUT`, `MUXF_L2SW_MAC_SMI_MDC`, `MUXF_L2SW_LED_FLASH0`, `MUXF_L2SW_LED_FLASH1`, `MUXF_L2SW_LED_ON0`, `MUXF_L2SW_LED_ON1`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 154 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
Direct includes: `dt-bindings/pinctrl/sppctl.h`. Consumers need those headers on the include path before preprocessing can expand this file.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `sppctl-sp7021` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. Direct numeric assignments did not show duplicate values in the parsed set.

## Test/build signals
A preprocessing smoke test should include this header and reference `MUXF_GPIO`, `MUXF_IOP`, `MUXF_L2SW_CLK_OUT`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Direct include dependencies should also be covered.
