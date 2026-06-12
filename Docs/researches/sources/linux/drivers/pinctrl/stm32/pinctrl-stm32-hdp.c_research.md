# Research: sources/linux/drivers/pinctrl/stm32/pinctrl-stm32-hdp.c

## Purpose
This file implements the STM32 Hardware Debug Port pinctrl/GPIO driver. HDP routes internal debug/observation signals to eight HDP lines and exposes GPIO-style output control for the `gpoval` selections.

## Important APIs/Data Structures
`struct stm32_hdp` stores device state, MMIO base, clock, pinctrl device, optional firewall grants, generic GPIO chip, saved mux/GPO state, and the SoC-specific function-name table. `stm32_hdp_pins[]` defines eight pins named HDP0-HDP7. Three function-name arrays describe 16 functions per HDP line for MP13, MP15, and MP25 variants.

The pinctrl ops provide one-pin groups. Pinmux exposes `HDP_FUNC_TOTAL` functions and maps each selector to one HDP line. GPIO uses `gpio_generic_chip` with set/clear/value registers and no input support.

## Control Flow
Probe allocates state, optionally requests firewall access, maps the HDP register resource, obtains the function-name table from OF match data, enables the clock, registers and enables pinctrl, initializes a generic GPIO chip, adds the gpiochip, enables HDP via `HDP_CTRL`, and logs the hardware version.

`stm32_hdp_pinmux_set_mux()` computes the selected function modulo 16, updates the four-bit mux field for the target HDP line in `HDP_MUX`, and saves the mux value for resume. Suspend saves `HDP_GPOSET`, selects sleep state, and disables the clock. Resume re-enables the clock, re-enables HDP, restores GPOSET and MUX, and selects default state. Remove disables HDP and releases firewall grants.

## Dependencies
The driver depends on platform/OF matching, pinctrl, pinmux, generic pinconf DT mapping, `gpio_generic_chip`, clocks, PM sleep ops, MMIO accessors, and optional STM32 firewall APIs.

## Integration Points
OF match data selects one of the MP13/MP15/MP25 function tables. Pinctrl states choose HDP mux functions, while GPIO consumers can drive `gpoval` outputs. The Kconfig symbol `PINCTRL_STM32_HDP` and Makefile object mapping build this file independently of the main STM32 pinctrl core.

## Risks
The function selector space assumes exactly 16 functions per line and a dense table of `HDP_PIN * HDP_FUNC` names. `stm32_hdp_pinmux_get_function_groups()` derives the group from `selector / 16`, so out-of-range selectors would index past the pin array if the pinctrl core ever supplied them. GPIO is output-only; consumers expecting input will fail by design. PM only saves GPOSET and mux state, not every HDP register.

## Test/Build Signals
Build with `CONFIG_PINCTRL_STM32_HDP`. Runtime signals include successful clock enable, pinctrl and gpiochip registration, HDP version debug log, and correct mux register updates for each HDP line. PM tests should confirm mux and GPO state survive suspend/resume. Firewall-enabled builds should validate grant and release paths.
