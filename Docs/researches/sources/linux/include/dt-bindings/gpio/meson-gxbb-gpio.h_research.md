# Research: sources/linux/include/dt-bindings/gpio/meson-gxbb-gpio.h

## Purpose
This header maps named `meson-gxbb-gpio` GPIO banks and pins to stable integer IDs consumed by device-tree GPIO specifiers and the matching GPIO/pinctrl driver.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_MESON_GXBB_GPIO_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 134 object-like constants and 0 function-like helper macros.
- Dominant macro families: `GPIODV` (30), `GPIOX` (23), `BOOT` (18), `GPIOY` (17), `GPIOZ` (16), `GPIOAO` (14).
- Numeric assignments: 134 constants parse as direct decimal/hex values, spanning `0` through `118`.
- Representative macros: `GPIOAO_0 = 0`, `GPIOAO_1 = 1`, `GPIOAO_2 = 2`, `GPIOAO_3 = 3`, `GPIOAO_4 = 4`, `GPIOAO_5 = 5`, `GPIOAO_6 = 6`, `GPIOAO_7 = 7`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
DTS board files include this header when specifying GPIO or pinctrl cells. The integer IDs must match the controller driver bank ordering; generic GPIO flags usually come from `dt-bindings/gpio/gpio.h` when a second flags cell is present.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Bank ordering is the main risk: a one-off pin ID shifts a physical line and can route reset, interrupt, or power-control GPIOs to the wrong pad. The large macro count increases review risk; automated checks for duplicate values within each expected namespace are useful before changing it.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For GPIO headers, useful validation is `dtbs_check` on board files that use the pins plus driver-side confirmation that bank sizes and offsets line up. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
