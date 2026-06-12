# Research: sources/linux/drivers/pinctrl/meson/pinctrl-amlogic-t7.c

## Purpose

`pinctrl-amlogic-t7.c` provides the Amlogic T7 peripheral pin controller description. It is a large SoC-specific inventory of T7 pins, mux groups, functions, GPIO banks, drive-strength-capable bank registers, AXG-style mux banks, and the platform-driver binding for the shared Meson pinctrl framework.

## Important APIs and data structures

- `t7_periphs_pins[]` lists all peripheral pins across banks B, C, X, W, D, E, Z, T, M, Y, H, and `GPIO_TEST_N`.
- Per-pin `..._pins[]` arrays define groups for storage, serial, display, audio, clocks, Ethernet, transport stream, PCIe clock request, and miscellaneous functions.
- `t7_periphs_groups[]` maps each concrete mux group to a numeric alternate-function value using the AXG `GROUP()` macro and exposes GPIO groups with `GPIO_GROUP()`.
- Function group arrays such as `emmc_groups[]`, `uart_ao_a_groups[]`, `spi5_groups[]`, `hdmirx_a_groups[]`, `tsin_d_groups[]`, and `mic_mute_groups[]` describe the groups selectable by each pinctrl function.
- `t7_periphs_functions[]` publishes all pinmux functions to the pinctrl core.
- `t7_periphs_banks[]` uses `BANK_DS()` rows for GPIO register offsets, IRQ ranges, and drive-strength control across the T7 banks.
- `t7_periphs_pmx_banks[]` and `t7_periphs_pmx_banks_data` provide the AXG 4-bit mux-register map.
- `t7_periphs_pinctrl_data` aggregates all tables and selects `meson_axg_pmx_ops`.

## Control flow

The module registers `t7_pinctrl_driver`. On a device-tree node compatible with `amlogic,t7-periphs-pinctrl`, the platform driver calls the shared `meson_pinctrl_probe` with `t7_periphs_pinctrl_data`. The common code uses the pin and bank tables to register GPIO/pinctrl services. Function selection flows from a pinctrl state to a function index, then to a group index, then through `meson_axg_pmx_ops` to write the group's function value into the mux register selected by the matching `BANK_PMX()` range.

GPIO mode is represented by mux value zero. The `.parse_dt = &meson_a1_parse_dt_extra` hook indicates the driver expects the newer register-resource arrangement used by A1-like controllers. Drive-strength support is available because all banks are declared with `BANK_DS()`.

## Dependencies

This file depends on `<dt-bindings/gpio/amlogic,t7-periphs-pinctrl.h>` for pin IDs, `pinctrl-meson.h` for the shared Meson pinctrl model, and `pinctrl-meson-axg-pmx.h` for AXG mux data structures/macros. It relies on `meson_pinctrl_probe`, `meson_axg_pmx_ops`, and `meson_a1_parse_dt_extra` from the shared Meson implementation.

## Integration points

The DT compatible string is `amlogic,t7-periphs-pinctrl`. Board DTS files bind peripheral pin states by using the function names from `t7_periphs_functions[]` and group names from `t7_periphs_groups[]`. The file integrates with GPIO and IRQ consumers through the T7 bank definitions and with pinmux consumers through the AXG mux helper. It also exposes always-on style functions such as `uart_ao_a`, `i2c0_ao`, and `pwm_ao_*` within the single T7 periphs table.

## Risks

- The table is broad and dense; function-number mistakes in `GROUP()` entries can affect unrelated peripherals sharing a bank.
- T7 has many similarly named variants, for example AO PWM high-impedance groups, multiple SPI controllers, and UART/I2C aliases across banks. DT group-name drift is a realistic maintenance risk.
- IRQ ranges are non-contiguous by bank order and must match the binding header. Incorrect ranges can make GPIO IRQs report on the wrong line.
- The mux bank register offsets are independent of GPIO bank register offsets; mixing those address domains would cause valid builds but wrong runtime muxing.
- All pinmux behavior assumes AXG 4-bit-per-pin encoding.

## Test/build signals

Build validation is successful compilation and module linkage against the Meson core and AXG pinmux helper. Runtime signals include clean probe of `amlogic-t7-pinctrl`, correct number of GPIOs, working pinctrl state selection for storage buses, UART/I2C/SPI controllers, HDMI/eDP/VX1-related pads, TS input groups, and Ethernet pins. Failures usually appear as unresolved DT group names, unexpected peripheral inactivity after selecting a pinctrl state, GPIO IRQ numbering errors, or drive-strength settings not applying.
