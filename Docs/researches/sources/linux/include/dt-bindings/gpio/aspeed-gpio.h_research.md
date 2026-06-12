# Research: sources/linux/include/dt-bindings/gpio/aspeed-gpio.h

## Purpose
This header provides the symbolic constants used by device-tree GPIO specifiers for `aspeed-gpio`/`gpio` GPIO controllers. This header provides constants for binding aspeed,*-gpio. The first cell in Aspeed's GPIO specifier is the GPIO ID. The macros below provide names for this. The second cell contains standard flag values specified in gpio.h.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_GPIO_ASPEED_GPIO_H`.
- Includes: `dt-bindings/gpio/gpio.h`.
- Public macro surface: 29 object-like constants and 1 function-like helper macros.
- Dominant macro families: `ASPEED` (29).
- Numeric assignments: 29 constants parse as direct decimal/hex values, spanning `0` through `28`.
- Representative macros: `ASPEED_GPIO_PORT_A = 0`, `ASPEED_GPIO_PORT_B = 1`, `ASPEED_GPIO_PORT_C = 2`, `ASPEED_GPIO_PORT_D = 3`, `ASPEED_GPIO_PORT_E = 4`, `ASPEED_GPIO_PORT_F = 5`, `ASPEED_GPIO_PORT_G = 6`, `ASPEED_GPIO_PORT_H = 7`.
- Helper macros encode structured cells or derived IDs: `ASPEED_GPIO(port, offset)`.

## Control flow
There is no runtime control flow; this is a preprocessor-only binding header. The only executable-looking behavior is macro expansion at DTS preprocessing or C compile time. Function-like macros combine their arguments with bit shifts, masks, arithmetic, or token pasting to produce the integer cell consumed by the relevant subsystem.

## Dependencies
The direct dependency set is deliberately small: `dt-bindings/gpio/gpio.h`. Those includes provide shared flag or event definitions that this binding reuses, while all other constants in this file are local macro definitions.

## Integration points
DTS board files include this header when specifying GPIO or pinctrl cells. The integer IDs must match the controller driver bank ordering; generic GPIO flags usually come from `dt-bindings/gpio/gpio.h` when a second flags cell is present.

## Risks
Because this is binding ABI, renumbering or reusing existing macro values can silently break existing device trees even when compilation still succeeds. Bank ordering is the main risk: a one-off pin ID shifts a physical line and can route reset, interrupt, or power-control GPIOs to the wrong pad.

## Test/build signals
A preprocessing smoke test should include this header from a minimal DTS or C snippet and reference several representative macros. Build signals should also confirm that the referenced include path(s) resolve in the kernel UAPI/dt-bindings include search path. For GPIO headers, useful validation is `dtbs_check` on board files that use the pins plus driver-side confirmation that bank sizes and offsets line up. No runtime unit test is implied by this file alone because it contains declarations, not executable code.
