# Research: sources/linux/include/dt-bindings/pinctrl/qcom,pmic-mpp.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `qcom,pmic-mpp`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_PINCTRL_QCOM_PMIC_MPP_H`.
- Includes: none.
- Public macro surface: 67 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PMIC` (22), `PM8018` (7), `PM8038` (6), `PM8901` (5), `PM8058` (4), `PM8921` (4).
- Value shape: direct numeric assignments span `0` through `7`; string constants: 6; alias constants: 0; expression constants: 0.
- Representative macros: `PM8058_MPP_VPH`, `PM8058_MPP_S3`, `PM8058_MPP_L2`, `PM8058_MPP_L3`, `PM8901_MPP_MSMIO`, `PM8901_MPP_DIG`, `PM8901_MPP_L5`, `PM8901_MPP_S4`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 67 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `qcom,pmic-mpp` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. String constants are ABI tokens, so spelling changes are breaking changes. Duplicate direct numeric values appear in 8 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `PM8058_MPP_VPH`, `PM8058_MPP_S3`, `PM8058_MPP_L2`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
