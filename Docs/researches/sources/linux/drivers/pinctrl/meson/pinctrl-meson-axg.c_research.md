# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson-axg.c

## Purpose

`pinctrl-meson-axg.c` is the SoC data driver for the Amlogic Meson AXG pin controller. It defines both peripheral and AO-bus pin domains, their mux groups/functions, GPIO bank layouts, AXG mux-bank maps, and platform-driver bindings for the shared Meson pinctrl core.

## Important APIs and data structures

- `meson_axg_periphs_pins[]` enumerates peripheral pins in GPIOZ, BOOT, GPIOA, GPIOX, and GPIOY banks.
- `meson_axg_aobus_pins[]` enumerates GPIOAO pins plus `GPIO_TEST_N`.
- Pin group arrays cover eMMC/NAND/NOR, SDIO, SPI, I2C, UART, Ethernet, PWM, SPDIF, JTAG, PDM, audio clocks, TDM, AO UART/I2C, remote input/output, AO PWM, and AO JTAG.
- `meson_axg_periphs_groups[]` and `meson_axg_aobus_groups[]` use AXG `GROUP()`/`GPIO_GROUP()` entries to attach hardware mux values to group names.
- `meson_axg_periphs_functions[]` and `meson_axg_aobus_functions[]` expose separate function lists for the periphs and AO domains.
- `meson_axg_periphs_banks[]` and `meson_axg_aobus_banks[]` describe GPIO register and IRQ ranges.
- `meson_axg_periphs_pmx_banks[]` and `meson_axg_aobus_pmx_banks[]` describe AXG mux register mapping.
- Two `struct meson_pinctrl_data` instances publish the periphs and AO-bus domains.

## Control flow

The platform driver `meson_axg_pinctrl_driver` binds either `amlogic,meson-axg-periphs-pinctrl` or `amlogic,meson-axg-aobus-pinctrl`. The selected match data is passed to `meson_pinctrl_probe`. The shared core registers the corresponding pinctrl/GPIO domain. Function selection uses `meson_axg_pmx_ops`, which reads group-specific mux values and bank-specific mux register metadata to program the hardware.

The AO-bus data includes `.parse_dt = meson8_aobus_parse_dt_extra`, reflecting the AO register layout used by the common Meson parser. Periphs data does not need that extra hook. GPIO mode is represented by function zero in both domains.

## Dependencies

The file includes `<dt-bindings/gpio/meson-axg-gpio.h>`, `pinctrl-meson.h`, and `pinctrl-meson-axg-pmx.h`. It depends on shared Meson probe, bank macros, function/group macros, AXG mux operations, and the AO-bus parser hook named in the data table.

## Integration points

Board DTS files bind one of two compatible strings: `amlogic,meson-axg-periphs-pinctrl` or `amlogic,meson-axg-aobus-pinctrl`. Peripheral consumers use group/function names from the matching domain. GPIO users depend on the bank tables, while mux users depend on the AXG mux bank data. The AO domain integrates always-on functions such as AO UART, AO I2C, remote input/output, PWM, and JTAG.

## Risks

- Periphs and AO domains have separate pin lists and bank maps; using a group name in the wrong DT node will not select the intended hardware.
- AXG uses many shared pads for UART/I2C/SPI/audio alternatives, so function-number errors can create valid but conflicting mux states.
- AO-bus parsing differs from periphs parsing; omitting the AO parse hook would make pull/GPIO register resources incorrect.
- The mux bank comments include a typo (`lask`), so maintainers should rely on field order rather than comments.
- `GPIO_TEST_N` is listed only in the AO pins but not covered by the AO mux bank range shown for GPIOAO_0 through GPIOAO_13; this means special-pin behavior should be reviewed carefully when used.

## Test/build signals

Build signals are successful compilation and linkage against `meson_axg_pmx_ops`. Runtime signals include successful probe of both AXG compatible nodes, correct registration of `periphs-banks` and `aobus-banks`, functional muxing for storage, serial, Ethernet, audio, and AO functions, and GPIO mode selection by requesting lines. AO-specific validation should include pull configuration and GPIO behavior because that domain uses extra DT parsing.
