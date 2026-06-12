# Research: sources/linux/include/dt-bindings/gpio/msc313-gpio.h

## Purpose
This header maps named `msc313-gpio` GPIO banks and pins to stable integer IDs consumed by device-tree GPIO specifiers and the matching GPIO/pinctrl driver.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_MSC313_GPIO_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 101 object-like constants and 0 function-like helper macros.
- Dominant macro families: `SSD20XD` (64), `MSC313` (37).
- Numeric assignments: 2 constants parse as direct decimal/hex values, spanning `0` through `0`.
- Representative macros: `MSC313_GPIO_FUART = 0`, `MSC313_GPIO_FUART_RX = (MSC313_GPIO_FUART + 0)`, `MSC313_GPIO_FUART_TX = (MSC313_GPIO_FUART + 1)`, `MSC313_GPIO_FUART_CTS = (MSC313_GPIO_FUART + 2)`, `MSC313_GPIO_FUART_RTS = (MSC313_GPIO_FUART + 3)`, `MSC313_GPIO_SR = (MSC313_GPIO_FUART_RTS + 1)`, `MSC313_GPIO_SR_IO2 = (MSC313_GPIO_SR + 0)`, `MSC313_GPIO_SR_IO3 = (MSC313_GPIO_SR + 1)`.

## Control flow
There is no runtime control flow. The header is a flat table of symbolic constants; consumers select a macro in DTS/C source, the preprocessor substitutes the numeric value, and the kernel binding parser or driver later interprets that value.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
DTS board files include this header when specifying GPIO or pinctrl cells. The integer IDs must match the controller driver bank ordering; generic GPIO flags usually come from `dt-bindings/gpio/gpio.h` when a second flags cell is present.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Bank ordering is the main risk: a one-off pin ID shifts a physical line and can route reset, interrupt, or power-control GPIOs to the wrong pad.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For GPIO headers, useful validation is `dtbs_check` on board files that use the pins plus driver-side confirmation that bank sizes and offsets line up. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
