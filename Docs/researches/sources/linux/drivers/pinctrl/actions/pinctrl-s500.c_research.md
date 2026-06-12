# Research: sources/linux/drivers/pinctrl/actions/pinctrl-s500.c

## Purpose

`pinctrl-s500.c` supplies the Actions Semi S500-specific pin, mux, pinconf, GPIO-port, and platform-driver data for the shared OWL pinctrl implementation. It describes the S500 register offsets, pad numbering, alternate functions, group-to-register mappings, pad pull/Schmitt support, GPIO interrupt layout, and DT compatible binding.

## Important APIs and data structures

- Register offset macros define S500 MFP control, pull control, Schmitt trigger, pad control, and drive registers: `MFCTL0..3`, `PAD_PULLCTL0..2`, `PAD_ST0..1`, `PAD_CTL`, and `PAD_DRV0..2`.
- `_GPIOA` through `_GPIOE`, `NUM_GPIOS`, and `_PIN()` define the linear pad namespace. S500 exposes GPIO ports A-D with 32 pins each and port E with 4 pins, followed by non-GPIO pads.
- `s500_pads[]` is the pinctrl pin descriptor list covering GPIO and non-GPIO pads.
- `enum s500_pinmux_functions` enumerates mux function IDs used in group function arrays and by `FUNCTION()` entries.
- Many static `<name>_mfp_pads` and `<name>_mfp_funcs` arrays describe muxable pad groups for interfaces such as NOR, RMII/SMII Ethernet, SPI, sensors, UARTs, I2S, PCM, keypad scan, JTAG, PWM, SD, I2C, LVDS, DSI, NAND, SPDIF, TS, and LCD.
- Drive groups use `<name>_drv_pads` arrays and `DRV_PG()` entries in `s500_groups[]`.
- Pad-level register descriptors use `PAD_ST_CONF()` and `PAD_PULLCTL_CONF()`, then `s500_padinfo[]` marks which pads support pull control and/or Schmitt trigger.
- `s500_gpio_ports[]` defines five GPIO ports and their data, direction, interrupt control, pending, mask, type, and shared-control offsets.
- `s500_pad_pinconf_arg2val()` and `s500_pad_pinconf_val2arg()` convert generic pinconf bias and Schmitt values to S500 hardware encodings.
- `s500_pinctrl_data` aggregates all SoC data for `owl_pinctrl_probe()`.

## Control flow

At init, `arch_initcall(s500_pinctrl_init)` registers `s500_pinctrl_driver`. A matching DT node with compatible `actions,s500-pinctrl` calls `s500_pinctrl_probe()`, which delegates to the common `owl_pinctrl_probe()` with `s500_pinctrl_data`.

The shared driver then uses `s500_pads`, `s500_functions`, and `s500_groups` for pinctrl and pinmux enumeration. Mux requests select the entry position of the requested function within a group's `*_mfp_funcs` array and program the group's `MFCTL` field. Drive-strength group pinconf requests program the `PAD_DRV` fields declared through `DRV_PG()`.

Pad pinconf requests use `s500_padinfo[]` to locate `PAD_PULLCTL` or `PAD_ST` fields. S500 supports pull-down and pull-up encodings only for pull-controlled pads; Schmitt trigger arguments are normalized to 0 or 1. Unsupported pinconf parameters return `-EOPNOTSUPP` from the SoC conversion callbacks or `-EINVAL` from the shared register lookup when a pad lacks the requested register descriptor.

GPIO and IRQ behavior is inherited from `pinctrl-owl.c`, using `NUM_GPIOS` and `s500_gpio_ports[]` to translate line offsets and dispatch parent interrupts.

## Dependencies

This file depends on Linux module and platform driver APIs, OF matching, pinctrl pin descriptors, and `pinctrl-owl.h`. It depends on the common OWL driver for all runtime operations. Device tree must provide the `actions,s500-pinctrl` compatible, MMIO resource, clock, and IRQs in the order expected by the five GPIO port descriptors.

## Integration points

The integration boundary is `s500_pinctrl_data`, which passes all S500 tables and conversion callbacks to the common driver. The platform driver binds via `.of_match_table`. Linux pinctrl consumers select functions by the function names emitted by `FUNCTION()`, and GPIO consumers use the first `NUM_GPIOS` pads. The `arch_initcall` registration makes the driver available early enough for other platform devices that need pinmux/GPIO setup during boot.

## Risks

- S500 function entries for I2C2 and SIRQ0-SIRQ2 are commented out, even though related pad names and pull controls exist; consumers expecting those mux functions may not be able to request them.
- Large static tables are sensitive to mismatches between enum function IDs, group function arrays, and `s500_functions[]` indexes.
- Several NAND data pads share the same pull-control bit, so changing one logical pad's pull state affects the whole data group.
- The common GPIO IRQ code assumes the platform IRQ count aligns with `s500_gpio_ports[]`; a DT mismatch can break GPIO IRQ mapping.
- S500 supports only pull-up and pull-down in its converter, so generic bias high-impedance or bus-hold requests are unsupported even though the common driver recognizes those parameters.
- Early `arch_initcall` registration means missing clocks or resources can fail probe before dependent devices initialize.

## Test/build signals

Compilation validates most macro-generated symbol names and table references. Runtime validation should include probing a DT node with `actions,s500-pinctrl`, checking pinctrl debugfs group/function enumeration, requesting representative mux groups for Ethernet, SD, UART, I2C, DSI/LVDS, and NAND, applying pull-up/pull-down and Schmitt pinconf where `s500_padinfo[]` permits them, testing drive-strength group pinconf, and exercising GPIO direction, get/set, and IRQ handling across ports A-E.
