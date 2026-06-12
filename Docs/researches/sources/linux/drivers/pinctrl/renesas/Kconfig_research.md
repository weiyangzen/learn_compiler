# Research: sources/linux/drivers/pinctrl/renesas/Kconfig

## Purpose

This Kconfig file defines the build-time configuration menu for Renesas SH, SH-Mobile, R-Car, R-Mobile, RZ, and EMMA Mobile pinctrl drivers. It wires architecture symbols to the common SH PFC framework and individual SoC table objects, and defines separate options for newer standalone Renesas pinctrl/GPIO drivers.

## Important APIs and Data Structures

The important entities are Kconfig symbols rather than C APIs:

- `PINCTRL_RENESAS` is the top-level menu option, defaulting on for `ARCH_RENESAS` or `SUPERH` and available for compile testing in other builds.
- `PINCTRL_SH_PFC` enables the common SH PFC pinctrl layer and selects `GENERIC_PINCONF`, `PINMUX`, and `PINCONF`.
- `PINCTRL_SH_PFC_GPIO` adds GPIO support for SH PFC and selects `GPIOLIB`.
- `PINCTRL_SH_FUNC_GPIO` enables legacy function GPIO support.
- `PINCTRL_PFC_*` symbols select individual legacy/common PFC SoC descriptions such as `PINCTRL_PFC_EMEV2`.
- `PINCTRL_RZA1`, `PINCTRL_RZA2`, `PINCTRL_RZG2L`, `PINCTRL_RZN1`, `PINCTRL_RZT2H`, and `PINCTRL_RZV2M` cover newer Renesas pinctrl implementations with their own dependency sets.

## Control Flow

Kconfig evaluation begins at `PINCTRL_RENESAS`. When a supported architecture symbol is enabled, this top-level option selects the relevant SoC-specific symbols. Each SoC option then selects the common support it needs, usually `PINCTRL_SH_PFC` or `PINCTRL_SH_PFC_GPIO`.

For compile-test builds, many SoC options become visible prompts even when the matching architecture is not selected. The newer RZ-family options have explicit `depends on OF`, architecture-or-`COMPILE_TEST` conditions, and select generic pinctrl group/function/config helpers as needed.

## Dependencies

This file depends on architecture symbols such as `ARCH_RENESAS`, `SUPERH`, `ARCH_EMEV2`, many `ARCH_R8A*` symbols, `ARCH_RZG2L`, `ARCH_R9A09G*`, and SuperH CPU subtype symbols. It also selects core kernel features including `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GPIOLIB`, `GPIOLIB_IRQCHIP`, `IRQ_DOMAIN_HIERARCHY`, and `REGULATOR` for specific drivers.

## Integration Points

The symbols defined here are consumed by `drivers/pinctrl/renesas/Makefile` to choose which `.o` files are built. They also guard code blocks in `core.c`, including OF match entries and platform ID entries for SoC-specific `struct sh_pfc_soc_info` objects.

The `PINCTRL_PFC_EMEV2` symbol specifically enables the `pfc-emev2.o` object and the `renesas,pfc-emev2` OF match path in the common SH PFC driver.

## Risks

Incorrect `select` relationships can produce objects without required common support or can omit GPIO functionality for SoCs that expose GPIOs. Architecture-driven selections are dense, so adding or renaming an SoC symbol must be mirrored in the Makefile and `core.c` guards.

Compile-test visibility helps catch build failures, but it can hide runtime dependency mistakes if a symbol selects only enough infrastructure to compile. The legacy function-GPIO option is intentionally separate and may affect GPIO base numbering and compatibility behavior in `gpio.c`.

## Test and Build Signals

Important build signals are successful `COMPILE_TEST` coverage for visible SoC prompts and architecture builds where `PINCTRL_RENESAS` defaults to enabled. Cross-checking `.config` output should show common support selected automatically when an individual SoC symbol is enabled.

A specific EMMA Mobile EV2 build should include `CONFIG_PINCTRL_PFC_EMEV2=y`, `CONFIG_PINCTRL_SH_PFC=y`, and the resulting `pfc-emev2.o` plus common `core.o`/`pinctrl.o` objects.
