# Research: sources/linux/include/dt-bindings/pinctrl/qcom,pmic-gpio.h

## Purpose
This header defines pin-controller binding constants: pin IDs, alternate functions, encoded pinmux cells, electrical options, or package selectors for `qcom,pmic-gpio`. It is part of the Linux device-tree ABI: DTS files include it for readable symbols, while provider drivers and schemas rely on the resulting values staying stable.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_PINCTRL_QCOM_PMIC_GPIO_H`.
- Includes: none.
- Public macro surface: 116 object-like constants and 0 function-like helper macros.
- Helper macros: none.
- Dominant macro families: `PM8058` (22), `PMIC` (18), `PM8038` (15), `PM8917` (12), `PM8941` (12), `PMA8084` (11).
- Value shape: direct numeric assignments span `0` through `7`; string constants: 10; alias constants: 49; expression constants: 0.
- Representative macros: `PMIC_GPIO_PULL_UP_30`, `PMIC_GPIO_PULL_UP_1P5`, `PMIC_GPIO_PULL_UP_31P5`, `PMIC_GPIO_PULL_UP_1P5_30`, `PMIC_GPIO_STRENGTH_NO`, `PMIC_GPIO_STRENGTH_HIGH`, `PMIC_GPIO_STRENGTH_MED`, `PMIC_GPIO_STRENGTH_LOW`.

## Control flow
There is no runtime control flow. The file is a flat binding table of 116 object-like constants; after preprocessing, the kernel or `dtc` sees only literal values in DTS/C consumers.

## Dependencies
The file has no direct `#include` dependencies. It depends only on the standard C/device-tree preprocessing path used for Linux dt-bindings headers.

## Integration points
DTS pinctrl states include this header and place its macros in pin configuration properties. The `qcom,pmic-gpio` pinctrl provider must interpret the same pin IDs, function IDs, or packed helper output when applying mux and electrical state.

## Risks
These constants describe board wiring. Renumbering pins or changing packed mux encodings can select the wrong pad/function while still compiling. String constants are ABI tokens, so spelling changes are breaking changes. Duplicate direct numeric values appear in 7 value slots, which may be valid across banks/namespaces but needs namespace-aware review.

## Test/build signals
A preprocessing smoke test should include this header and reference `PMIC_GPIO_PULL_UP_30`, `PMIC_GPIO_PULL_UP_1P5`, `PMIC_GPIO_PULL_UP_31P5`. Run `dtbs_check` on DTS users and verify pinctrl provider probe logs accept the referenced states. Because the header is self-contained, the include smoke test mainly checks syntax and macro expansion.
