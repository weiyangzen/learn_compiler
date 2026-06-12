# Research: sources/linux/drivers/pinctrl/actions/pinctrl-s900.c

## Purpose

`pinctrl-s900.c` supplies the Actions Semi S900-specific pinctrl data and platform driver for the shared OWL implementation. Compared with S500/S700, it has a larger and differently numbered GPIO layout, additional port F and SGPIO pads, two NAND controllers, two CSI interfaces, USB20/USB30/GPU/ERAM functions, four-state pull encoding, and group-level slew-rate support through `PAD_SR` registers.

## Important APIs and data structures

- Register macros include the common mux, pull, Schmitt, pad, and drive registers plus S900-only slew-rate registers `PAD_SR0..2`.
- `_GPIOA` through `_GPIOF`, `NUM_GPIOS`, and `_PIN()` define a non-uniform pad namespace: ports A/B/E have 32 GPIOs, C has 12, D has 30, F has 8, followed by SGPIO non-GPIO pads.
- `s900_pads[]` describes all S900 pads.
- `enum s900_pinmux_functions` lists S900 mux IDs, including ERAM, Ethernet, SPI, sensors, UARTs, I2S/PCM, JTAG, PWM, SD0-SD3, I2C0-I2C5, LVDS, USB20, USB30, GPU, MIPI CSI0/CSI1, MIPI DSI, NAND0/NAND1, SPDIF, and SIRQ.
- Mux group arrays are collected in `s900_groups[]` with `MUX_PG()`. Drive groups use `DRV_PG()`, and S900 also declares slew-rate groups with `SR_PG()`.
- Function group arrays are collected in `s900_functions[]`, making the group names available to the common pinmux callbacks.
- `PAD_PULLCTL_CONF()` entries encode one-bit NAND data pulls and two-bit pulls for many other pads. `PAD_ST_CONF()` entries encode Schmitt trigger support.
- `s900_padinfo[]` maps pads to pull and/or Schmitt descriptors.
- `s900_gpio_ports[]` defines six GPIO ports and S900-specific interrupt register offsets.
- `enum s900_pinconf_pull` supports high impedance, pull-down, pull-up, and bus-hold encodings.
- `s900_pad_pinconf_arg2val()` and `s900_pad_pinconf_val2arg()` translate generic bias bus-hold, high-impedance, pull-down, pull-up, and Schmitt enable parameters.
- `s900_pinctrl_data` aggregates the S900 SoC contract for `owl_pinctrl_probe()`.

## Control flow

`arch_initcall(s900_pinctrl_init)` registers the S900 platform driver. A DT node compatible with `actions,s900-pinctrl` calls `s900_pinctrl_probe()`, which delegates to `owl_pinctrl_probe()` with `s900_pinctrl_data`.

The common driver uses `s900_pads`, `s900_functions`, and `s900_groups` to service pinctrl and mux requests. Mux selection writes `MFCTL` fields. Group pinconf requests for drive strength use `PAD_DRV` descriptors; group pinconf requests for slew rate use the S900 `PAD_SR` descriptors added with `SR_PG()`.

Pad pinconf requests consult `s900_padinfo[]` and then use the S900 converters. Unlike S500/S700, S900 exposes four bias states for pads whose pull-control width supports them: high impedance, pull-down, pull-up, and bus-hold. Schmitt trigger requests are still normalized to a boolean register value.

GPIO and GPIO IRQ control are inherited from `pinctrl-owl.c`, with S900's six-port table driving offset translation, direction/data register access, interrupt pending/mask/type handling, and parent IRQ dispatch.

## Dependencies

This file depends on Linux platform driver, OF, module, and pinctrl APIs plus the shared `pinctrl-owl.h` contract. Runtime support depends on the common OWL implementation and on a DT node with compatible `actions,s900-pinctrl`, a mapped register resource, a clock, and IRQ resources consistent with `s900_gpio_ports[]`.

## Integration points

`s900_pinctrl_data` is the only object handed to the shared probe. Board DTS files integrate through the generated pinctrl function and group names, including S900-specific names for ERAM, dual NAND, dual CSI, MIPI DSI, GPU, USB, and SGPIO-related controls. GPIO consumers see the first `NUM_GPIOS` pads as GPIOs, while SGPIO pads after `_PIN()` remain pinctrl pads but not GPIO lines. Group-level slew-rate support integrates with generic `PIN_CONFIG_SLEW_RATE`.

## Risks

- S900 has non-uniform GPIO port sizes and a distinct port F base; incorrect assumptions that all ports are 32 pins would break offset translation and IRQ handling.
- Some pull-control groups share one bit across NAND data lanes, so per-pad bias requests can affect an entire bus lane group.
- One-bit pull fields cannot represent all four `s900_pinconf_pull` states, even though the converter supports all generic bias modes; table width determines what is actually writable.
- S900 is the only listed Actions file using `SR_PG()` and `PAD_SR` registers, so common slew-rate code changes need explicit S900 validation.
- The file has many table relationships across pad IDs, mux enum values, group function arrays, and register fields; small inconsistencies can compile but produce wrong mux or pinconf behavior.
- GPIO IRQ parent resources must match six ports; missing or reordered IRQs can break interrupt mapping.

## Test/build signals

Build success validates macro naming and static table references. Runtime validation should include probe with `actions,s900-pinctrl`, enumeration of S900-specific functions, mux requests for Ethernet, SD, UART, I2C, ERAM, NAND0/NAND1, MIPI CSI/DSI, USB, and GPU-related groups, drive-strength and slew-rate group pinconf, all four supported generic bias modes on pads with two-bit pull fields, Schmitt trigger reads/writes, GPIO get/set across ports A-F, and GPIO IRQ tests with representative ports.
