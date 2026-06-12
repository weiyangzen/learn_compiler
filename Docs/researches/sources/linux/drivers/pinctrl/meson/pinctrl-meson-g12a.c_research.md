# Research: sources/linux/drivers/pinctrl/meson/pinctrl-meson-g12a.c

## Purpose

`pinctrl-meson-g12a.c` describes the Amlogic Meson G12A pin controller for both peripheral and AO-bus domains. It provides pin descriptors, mux groups, function lists, GPIO bank layouts with drive-strength support, AXG mux-bank maps, a small AO parse hook, and OF/platform driver registration.

## Important APIs and data structures

- `meson_g12a_periphs_pins[]` lists GPIOZ, GPIOH, BOOT, GPIOC, GPIOA, and GPIOX pins.
- `meson_g12a_aobus_pins[]` lists GPIOAO and GPIOE pins in the AO domain.
- Group arrays define storage buses, SPI, SDIO/SD card, I2C, UART, ISO7816, Ethernet, PWM, CEC, JTAG, BT.656-like video, TS input, HDMI TX, PDM, SPDIF, MCLK, TDM, PCIe clock request, AO UART/I2C/remote/PWM/JTAG/CEC/TS/SPDIF/TDM/MCLK functions.
- `meson_g12a_periphs_groups[]` and `meson_g12a_aobus_groups[]` map group names to AXG mux values.
- `meson_g12a_periphs_functions[]` and `meson_g12a_aobus_functions[]` expose the public function lists.
- `meson_g12a_periphs_banks[]` and `meson_g12a_aobus_banks[]` use `BANK_DS()` and IRQ IDs from the G12A GPIO interrupt binding.
- `meson_g12a_periphs_pmx_banks[]` and `meson_g12a_aobus_pmx_banks[]` map pins to AXG mux registers.
- `meson_g12a_aobus_parse_dt_extra()` aliases `reg_pull` and `reg_pullen` to `reg_gpio`.

## Control flow

The module registers `meson_g12a_pinctrl_driver`. DT compatible strings select either periphs or AO-bus pinctrl data, then `meson_pinctrl_probe` registers the selected domain. Pinctrl function selection uses `meson_axg_pmx_ops`, which writes the mux value stored in each group into the 4-bit field for every pin in that group.

For AO-bus nodes, `meson_g12a_aobus_parse_dt_extra()` runs during shared DT parsing and points pull and pull-enable access at the GPIO regmap. This matters because the AO bank places those controls in the GPIO register region. GPIO mode uses mux value zero.

## Dependencies

The file includes `<dt-bindings/gpio/meson-g12a-gpio.h>`, `<dt-bindings/interrupt-controller/amlogic,meson-g12a-gpio-intc.h>`, `pinctrl-meson.h`, and `pinctrl-meson-axg-pmx.h`. It depends on the common Meson probe and AXG pinmux implementation.

## Integration points

The driver exposes `amlogic,meson-g12a-periphs-pinctrl` and `amlogic,meson-g12a-aobus-pinctrl`. Consumers bind by group/function names from the appropriate domain. GPIO IRQ integration uses symbolic `IRQID_*` constants from the G12A interrupt binding, rather than raw numeric ranges. The AO domain includes GPIOE even though the comments note GPIOE is physically located in the AO bank.

## Risks

- G12A splits GPIOE into the AO domain with offsets starting at bit 16 in several registers. Incorrect offsets would affect GPIOAO and GPIOE lines together.
- The AO parse hook intentionally aliases pull register maps to GPIO; removing or changing it would break AO bias configuration.
- Group/function tables cover many overlapping audio/video/serial alternatives; name drift or mux-value mistakes can select a valid but unintended function.
- Bank IRQ identifiers must stay aligned with the interrupt-controller binding.
- Periphs and AO-bus tables use separate mux-bank maps; cross-domain group use in DT will fail or misconfigure pins.

## Test/build signals

Build validation includes compiling with both GPIO and interrupt-controller binding headers. Runtime signals include successful probe of periphs and AO-bus nodes, correct GPIO IRQ mapping by `IRQID_*`, working AO pull configuration, and functional muxing for storage, Ethernet, UART/I2C/SPI, HDMI/CEC, TDM/PDM/SPDIF, and PCIe clock request groups. Regression tests should include GPIOE in the AO domain because it uses shifted register fields.
