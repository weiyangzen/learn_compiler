# Research: sources/linux/include/dt-bindings/gpio/amlogic-c3-gpio.h

## Purpose
Defines GPIO line numbers for the Amlogic C3 GPIO binding. It maps named GPIO banks and pin numbers to a single linear numbering space for DTS consumers.

## Important APIs/Data Structures
Exports `GPIOE_0` through `GPIOE_4`, `GPIOB_0` through `GPIOB_14`, `GPIOC_0` through `GPIOC_6`, `GPIOX_0` through `GPIOX_13`, `GPIOD_0` through `GPIOD_6`, `GPIOA_0` through `GPIOA_5`, and `GPIO_TEST_N`.

## Control Flow
No code executes. Device tree uses these constants in GPIO or pinctrl specifiers, and the C3 pinctrl/GPIO driver maps the linear ID to the appropriate bank and bit.

## Dependencies
No includes. It depends on the Amlogic C3 pinctrl/GPIO provider using the same linear numbering.

## Integration Points
Used by Amlogic C3 board and SoC DTS files to name GPIO lines for resets, enables, interrupts, regulators, and pinctrl states.

## Risks
The header is SoC-specific; bank names overlap with other Amlogic chips but numeric ordering differs. A wrong line number can control a different physical pin while compiling cleanly.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful GPIO descriptor lookup and observed pin behavior matching the selected `GPIO*_N` macro.
