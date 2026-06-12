# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson-a1.c

## Purpose

`pinctrl-meson-a1.c` defines the peripheral pin controller data for the Amlogic Meson A1 SoC. It supplies the shared Meson pinctrl driver with A1 pin descriptors, alternate-function groups, function groupings, GPIO/drive-strength banks, AXG mux-bank metadata, and the platform-driver match table.

## Important APIs and data structures

- `meson_a1_periphs_pins[]` describes GPIOP, GPIOB, GPIOX, GPIOF, and GPIOA pins.
- The group pin arrays cover PSRAM, SD card, SPI flash, I2C, UART, PWM, high-impedance PWM outputs, TDM, SPI, PDM, clock outputs, remote input/output, JTAG/SW, SPDIF, CEC, VAD audio, test output, and mute controls.
- `meson_a1_periphs_groups[]` binds each group to an AXG mux function number with `GROUP()` and includes GPIO groups with `GPIO_GROUP()`.
- Function group arrays such as `psram_groups[]`, `pwm_a_groups[]`, `sdcard_groups[]`, `tdm_a_groups[]`, and `tdm_vad_groups[]` provide the group names returned for each pinctrl function.
- `meson_a1_periphs_functions[]` exposes the public pinmux function list.
- `meson_a1_periphs_banks[]` uses `BANK_DS()` for GPIO register layout and drive-strength offsets.
- `meson_a1_periphs_pmx_banks[]` maps pin ranges to AXG mux registers.
- `meson_a1_periphs_pinctrl_data` aggregates the SoC data and selects `meson_axg_pmx_ops` plus `meson_a1_parse_dt_extra`.

## Control flow

The file registers `meson_a1_pinctrl_driver`. A DT node compatible with `amlogic,meson-a1-periphs-pinctrl` provides `meson_a1_periphs_pinctrl_data` to `meson_pinctrl_probe`. The common driver registers the pin controller, GPIO chip, and pinmux callbacks from this data. A mux request selects a function/group pair, obtains the group-specific AXG function value, locates the bank covering each pin, and writes the 4-bit field in the mux register. GPIO requests force function value zero.

The A1-specific extra parse hook is important because this controller stores pull, GPIO, and mux resources in the newer layout expected by the shared parser variant.

## Dependencies

The file includes `<dt-bindings/gpio/meson-a1-gpio.h>`, `pinctrl-meson.h`, and `pinctrl-meson-axg-pmx.h`. It depends on shared Meson definitions such as `MESON_PIN`, `BANK_DS`, `FUNCTION`, `meson_pinctrl_probe`, `meson_axg_pmx_ops`, and `meson_a1_parse_dt_extra`.

## Integration points

The DT compatible string is `amlogic,meson-a1-periphs-pinctrl`. Peripheral nodes select groups by names in this file, including bus-sensitive groups for PSRAM, SD card, SPI flash, and SPI, plus audio/control groups such as TDM, PDM, VAD, SPDIF, and mute. GPIO consumers integrate through bank definitions for P/B/X/F/A. Pinmux integration is entirely through the common AXG mux operations.

## Risks

- Some comments contain spelling inconsistencies such as `pmw`, while exported group/function names use `pwm`; future edits should follow the actual symbol names.
- A1 exposes many alternate placements for I2C, UART, PWM, and SPI. Group-name or function-number mistakes can make DT states select a valid but wrong pad.
- PSRAM pins occupy GPIOP and are boot/memory sensitive; muxing those pads incorrectly can have early-boot or reliability impact.
- The driver assumes all A1 mux banks use AXG 4-bit fields starting at the listed offsets.
- Drive-strength offsets are bank-local and must remain aligned with the `BANK_DS()` register map.

## Test/build signals

Build signals are successful compilation with the Meson AXG pinmux helper. Runtime signals include successful probe of `meson-a1-pinctrl`, correct GPIO bank registration for P/B/X/F/A, and functional DT pinctrl states for PSRAM, SD card, SPI flash, UART, I2C, PWM, and audio paths. Useful diagnostics include checking for unresolved pinctrl group names, failed GPIO requests, wrong mux values on shared X/F/A pads, and drive-strength settings not taking effect.
