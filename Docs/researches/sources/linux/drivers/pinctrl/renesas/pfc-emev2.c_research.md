# Research: sources/linux/drivers/pinctrl/renesas/pfc-emev2.c

## Purpose

This file provides the Renesas EMMA Mobile EV2 pin-function-controller data consumed by the common SH PFC core. It describes EV2 pins, data enums, mux marks, pin groups, functions, and configuration registers, and exports `emev2_pinmux_info` for the common `sh-pfc` platform driver.

## Important APIs and Data Structures

- `CPU_ALL_PORT()` and `CPU_ALL_NOGP()` expand repetitive port and no-GPIO pin declarations.
- The main enum defines `PINMUX_DATA_*`, `PINMUX_FUNCTION_*`, function enum IDs, mark enum IDs, and selectable mux encodings.
- `pinmux_pins[]` lists GPIO-capable ports and no-GPIO LCD pins through SH PFC pin macros.
- `pinmux_data[]` maps data/mark enum IDs to the function-selection enum sequence used by `sh_pfc_config_mux()`.
- `EMEV_MUX_PIN()` creates simple one-pin group pin and mux arrays.
- `pinmux_groups[]` lists all EV2 pin groups, including system, external memory, camera, CF, DTV, IIC, JTAG, LCD/YUV, NTSC, PWM, SD/SDI, UART, USB, and USI groups.
- `pinmux_functions[]` maps function names to their group-name arrays.
- `pinmux_config_regs[]` describes GPSR and CHG_PINSEL registers with fixed-width and variable-width fields.
- `const struct sh_pfc_soc_info emev2_pinmux_info` aggregates the exported SoC data.

## Control Flow

The file has no active probe path. When `CONFIG_PINCTRL_PFC_EMEV2` is enabled, `core.c` includes an OF match entry for `renesas,pfc-emev2` whose match data points to `emev2_pinmux_info`. During `sh-pfc` probe, the common core consumes the arrays in this file to register pinctrl groups/functions and to program mux registers.

For a requested function, the common pinctrl layer resolves a group to mux marks from `pinmux_groups[]`. The core then walks `pinmux_data[]`, resolves each enum ID to a field in `pinmux_config_regs[]`, and writes the corresponding register values.

## Dependencies

This file includes `<linux/kernel.h>` and local `sh_pfc.h`. It depends heavily on SH PFC macros such as `PORT_ALL`, `PINMUX_DATA`, `PINMUX_IPSR_NOFN`, `SH_PFC_PIN_GROUP`, `SH_PFC_FUNCTION`, `PINMUX_CFG_REG`, `PINMUX_CFG_REG_VAR`, and bus-data group helpers.

It is built by `Makefile` when `CONFIG_PINCTRL_PFC_EMEV2` is selected, and it integrates with `core.c` through the external `emev2_pinmux_info` symbol.

## Integration Points

The external integration point is the `renesas,pfc-emev2` compatible string in the common core's OF table. Device-tree pinctrl states reference the group and function names defined here. The function set includes `ab`, `cam`, `cf`, `dtv`, `iic0`, `iic1`, `jtag`, `lcd`, `ntsc`, `pwm0`, `pwm1`, `sd`, `sdi0`, `sdi1`, `sdi2`, `uart1`, `uart2`, `uart3`, `usb`, and `usi*` functions.

`pinmux_config_regs[]` programs hardware registers beginning around `0xe0140200`, including GPSR and CHG_PINSEL blocks.

## Risks

The file is table-dense and macro-generated, so enum order and array alignment are critical. A missing terminal zero in a `pinmux_data` sequence, wrong mark-to-enum mapping, or mismatched group pins/mux arrays can cause mux setup failure or incorrect hardware routing.

Variable-width config-register declarations are particularly risk-prone because reserved fields, enum counts, and bit widths must match exactly. `core.c` debug validation can detect many conflicts, orphan groups, and enum duplication issues, but only in suitable debug builds.

## Test and Build Signals

Build signals include successful compilation of `pfc-emev2.o` and successful linking of `emev2_pinmux_info` into `core.o` when `CONFIG_PINCTRL_PFC_EMEV2=y`. A probe with a `renesas,pfc-emev2` node should log `emev2_pfc support registered`.

Functional tests should enumerate pinctrl groups/functions through debugfs and apply representative states for single-pin groups, bus-width variants such as CF/SDI data groups, and variable selector groups such as LCD, AB, USI, HSI, and UART selections. Debug builds should be checked for zero SH PFC table-validation errors.
