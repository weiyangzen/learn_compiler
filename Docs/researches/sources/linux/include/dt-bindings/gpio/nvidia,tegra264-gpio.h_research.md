# Research: sources/linux/include/dt-bindings/gpio/nvidia,tegra264-gpio.h

## Purpose
This header provides the symbolic constants used by device-tree GPIO specifiers for `tegra264-gpio`/`nvidia` GPIO controllers. This header provides constants for binding nvidia,tegra264-gpio*. The first cell in Tegra's GPIO specifier is the GPIO ID. The macros below provide names for this. The second cell contains standard flag values specified in gpio.h.

## Important APIs/data structures
- Include guard: `_DT_BINDINGS_GPIO_TEGRA264_GPIO_H`.
- Includes: `dt-bindings/gpio/gpio.h`.
- Public macro surface: 29 object-like constants and 3 function-like helper macros.
- Dominant macro families: `TEGRA264` (29).
- Numeric assignments: 29 constants parse as direct decimal/hex values, spanning `0` through `18`.
- Representative macros: `TEGRA264_MAIN_GPIO_PORT_T = 0`, `TEGRA264_MAIN_GPIO_PORT_U = 1`, `TEGRA264_MAIN_GPIO_PORT_V = 2`, `TEGRA264_MAIN_GPIO_PORT_W = 3`, `TEGRA264_MAIN_GPIO_PORT_AL = 4`, `TEGRA264_MAIN_GPIO_PORT_Y = 5`, `TEGRA264_MAIN_GPIO_PORT_Z = 6`, `TEGRA264_MAIN_GPIO_PORT_X = 7`.
- Helper macros encode structured cells or derived IDs: `TEGRA264_MAIN_GPIO(port, offset)`, `TEGRA264_AON_GPIO(port, offset)`, `TEGRA264_UPHY_GPIO(port, offset)`.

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
