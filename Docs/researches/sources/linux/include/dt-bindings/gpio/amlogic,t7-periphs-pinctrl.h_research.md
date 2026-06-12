# Research: sources/linux/include/dt-bindings/gpio/amlogic,t7-periphs-pinctrl.h

## Purpose
Defines GPIO line numbers for the Amlogic T7 peripheral pinctrl/GPIO binding. The constants map named banks and pins to the linear GPIO numbers used in device tree.

## Important APIs/Data Structures
Exports banked GPIO macros such as `GPIOB_*`, `GPIOC_*`, `GPIOX_*`, `GPIOD_*`, `GPIOE_*`, `GPIOZ_*`, `GPIOW_*`, `GPIOT_*`, `GPIOM_*`, `GPIOY_*`, `GPIOH_*`, and `GPIO_TEST_N`.

## Control Flow
No executable flow. DTS files use these pin constants in GPIO specifiers or pinctrl descriptions, and the Amlogic pinctrl/GPIO provider converts the number to a bank/pin register offset.

## Dependencies
No includes. It depends on the Amlogic T7 pinctrl provider exposing the same linear numbering order.

## Integration Points
Used by T7 board and SoC DTS files for peripheral GPIOs, pin muxing, interrupts, resets, regulators, and other line-based controls.

## Risks
GPIO numbering is board-visible DT ABI. Bank order is not alphabetical across all SoCs, so copying constants from a related Amlogic header can misaddress pins. `GPIO_TEST_N` is a special named line at the end of the range.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals include correct GPIO lookup, pinctrl state application, and peripheral behavior tied to the expected physical pin.
