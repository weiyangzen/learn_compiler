# Research: sources/linux/drivers/pinctrl/spear/pinctrl-spear.h

## Purpose

This header defines the data model and helper macros for ST SPEAr pinmux machine data. It is the contract between SoC-specific SPEAr pinctrl table files and the common implementation in `pinctrl-spear.c`.

## Important APIs/Data Structures

Key structures include `spear_pmx_mode`, `spear_muxreg`, `spear_gpio_pingroup`, `spear_modemux`, `spear_pingroup`, `spear_function`, `spear_pinctrl_machdata`, and `spear_pmx`. Macros `DEFINE_MUXREG`, `DEFINE_2_MUXREG`, and `GPIO_PINGROUP` help define mux register groups. Inline helpers `pmx_readl` and `pmx_writel` wrap regmap access. Pin-list macros `SPEAR_PIN_0_TO_101` and `SPEAR_PIN_102_TO_245` provide PLGPIO pin descriptors.

## Control Flow

The header itself has no runtime flow except inline regmap wrappers. SoC-specific data built with these structures is passed into `spear_pinctrl_probe`, which uses the function/group/mode/muxreg arrays to answer pinctrl core queries and program registers.

## Dependencies

It depends on Linux GPIO driver declarations, IO, pinctrl, regmap, and integer types. It declares exported common helpers implemented in `pinctrl-spear.c`.

## Integration Points

Unlisted SPEAr SoC table files use this header to define machine data. The listed common core consumes that data, and PLGPIO-related pin descriptors align GPIO numbering with pinctrl pin IDs.

## Risks

The machine-data model relies heavily on pointer arrays and static table correctness. Register placeholders can be patched by `pmx_init_addr`, so placeholder values must be consistent. GPIO pin descriptors must keep GPIO-capable pins first and identically numbered to the GPIO controller, as noted by the header comments. The large pin macros are convenient but can hide numbering mistakes if modified.

## Test/Build Signals

Build signals include successful compilation of SoC-specific SPEAr table files using these macros and prototypes. Runtime signals include correct group/function enumeration, mux register writes via regmap, GPIO pingroup activation, and mode-specific filtering.
