# Research: sources/linux/include/dt-bindings/gpio/uniphier-gpio.h

## Purpose
This header maps named `uniphier-gpio` GPIO banks and pins to stable integer IDs consumed by device-tree GPIO specifiers and the matching GPIO/pinctrl driver.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_GPIO_UNIPHIER_H`.
- Includes: none; the header is self-contained.
- Public macro surface: 2 object-like constants and 2 function-like helper macros.
- Dominant macro families: `UNIPHIER` (2).
- Numeric assignments: 1 constants parse as direct decimal/hex values, spanning `8` through `8`.
- Representative macros: `UNIPHIER_GPIO_LINES_PER_BANK = 8`, `UNIPHIER_GPIO_IRQ_OFFSET = ((UNIPHIER_GPIO_LINES_PER_BANK) * 15)`, `UNIPHIER_GPIO_PORT(bank, line)`, `UNIPHIER_GPIO_IRQ(n)`.
- Helper macros encode structured cells or derived IDs: `UNIPHIER_GPIO_PORT(bank, line)`, `UNIPHIER_GPIO_IRQ(n)`.

## Control flow
There is no runtime control flow; this is a preprocessor-only binding header. The only executable-looking behavior is macro expansion at DTS preprocessing or C compile time. Function-like macros combine their arguments with bit shifts, masks, arithmetic, or token pasting to produce the integer cell consumed by the relevant subsystem.

## Dependencies
The file has no direct includes, so its only dependency is the C preprocessor/device-tree preprocessing environment that expands macros before dtc or C compilation.

## Integration points
DTS board files include this header when specifying GPIO or pinctrl cells. The integer IDs must match the controller driver bank ordering; generic GPIO flags usually come from `dt-bindings/gpio/gpio.h` when a second flags cell is present.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Bank ordering is the main risk: a one-off pin ID shifts a physical line and can route reset, interrupt, or power-control GPIOs to the wrong pad.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. For GPIO headers, useful validation is `dtbs_check` on board files that use the pins plus driver-side confirmation that bank sizes and offsets line up. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
