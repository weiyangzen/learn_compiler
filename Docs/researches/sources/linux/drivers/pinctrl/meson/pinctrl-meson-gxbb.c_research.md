# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson-gxbb.c

## Purpose

`pinctrl-meson-gxbb.c` is the Meson GXBB pinctrl data driver. Unlike AXG-generation files, it uses the older Meson8 pinmux operations and describes periphs and AO-bus domains with Meson8-style group data, GPIO bank layouts, function lists, and OF/platform binding.

## Important APIs and data structures

- `meson_gxbb_periphs_pins[]` lists periphs-domain GPIOZ, GPIOH, BOOT, CARD, GPIODV, GPIOY, GPIOX, and GPIOCLK pins.
- `meson_gxbb_aobus_pins[]` lists GPIOAO pins plus `GPIO_TEST_N`.
- The group arrays cover eMMC/NAND/NOR, SPI, SD card, SDIO, UART, I2C, Ethernet, PWM variants, HDMI hotplug/I2C, I2S, SPDIF, general clock output, TS input, AO UART/I2C, remote input, AO PWM, AO I2S/SPDIF, and CEC.
- `meson_gxbb_periphs_groups[]` and `meson_gxbb_aobus_groups[]` are Meson8-style mux group tables, built for `meson8_pmx_ops`.
- `meson_gxbb_periphs_functions[]` and `meson_gxbb_aobus_functions[]` expose the selectable pinctrl functions.
- `meson_gxbb_periphs_banks[]` and `meson_gxbb_aobus_banks[]` define GPIO register offsets and IRQ ranges with `BANK()`.
- `meson_gxbb_periphs_pinctrl_data` and `meson_gxbb_aobus_pinctrl_data` select `meson8_pmx_ops`; the AO data also selects `meson8_aobus_parse_dt_extra`.

## Control flow

The platform driver binds `amlogic,meson-gxbb-periphs-pinctrl` or `amlogic,meson-gxbb-aobus-pinctrl` and passes the corresponding data table to `meson_pinctrl_probe`. The common core registers pinctrl/GPIO services. When a mux state is selected, `meson8_pmx_ops` interprets the group data produced by the Meson8 macros from `pinctrl-meson8-pmx.h`, rather than the AXG 4-bit-per-pin data model.

GPIO and pin configuration use the bank register offsets in the `BANK()` tables. The AO domain uses the Meson8 AO parser hook because its register layout differs from the periphs domain.

## Dependencies

The file includes `<dt-bindings/gpio/meson-gxbb-gpio.h>`, `pinctrl-meson.h`, and `pinctrl-meson8-pmx.h`. It depends on `meson_pinctrl_probe`, `meson8_pmx_ops`, and `meson8_aobus_parse_dt_extra`.

## Integration points

Board DTS files use the GXBB compatible strings and group/function names from this file. The driver integrates with legacy Meson8 pinmux infrastructure, not the AXG helper. GPIO consumers rely on bank definitions for X/Y/DV/H/Z/CARD/BOOT/CLK and AO. Media-oriented integrations include HDMI, I2S, SPDIF, Ethernet, and TS input groups.

## Risks

- This file uses Meson8 pinmux encoding, while newer neighboring Meson files use AXG encoding. Accidentally applying AXG assumptions to GXBB tables would be wrong.
- Periphs and AO domains have different parsers and bank maps; group names must be used under the compatible node that owns the pins.
- Several functions are split by pad location, such as PWM and TS input variants, increasing DT naming risk.
- GPIO bank IRQ ranges are raw numeric ranges and must match the GXBB binding header.
- The file uses `BANK()` rather than `BANK_DS()`, so drive-strength handling is not described here.

## Test/build signals

Build signals include successful compilation with `pinctrl-meson8-pmx.h` and linkage to `meson8_pmx_ops`. Runtime signals include successful probe of both compatible nodes, working mux selection for storage, UART/I2C/SPI, Ethernet, HDMI/I2S/SPDIF, TS input, and AO functions, plus correct GPIO and GPIO IRQ behavior across the large DV/X/Y/BOOT banks. A key validation point is that Meson8-style mux register programming works and is not confused with AXG 4-bit mux fields.
