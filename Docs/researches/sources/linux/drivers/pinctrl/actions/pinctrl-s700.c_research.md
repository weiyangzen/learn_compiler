# Research: sources/linux/drivers/pinctrl/actions/pinctrl-s700.c

## Purpose

`pinctrl-s700.c` supplies the Actions Semi S700-specific tables and platform driver for the shared OWL pinctrl implementation. It is closely related to S500 but expands GPIO port E, adds RGMII-oriented Ethernet pins, enables additional mux functions such as I2C2, BT, and SIRQ dummy groups, and provides S700-specific pull, Schmitt, drive, and interrupt register layouts.

## Important APIs and data structures

- Register macros define S700 mux, pull, Schmitt, pad, and drive register offsets: `MFCTL0..3`, `PAD_PULLCTL0..2`, `PAD_ST0..1`, `PAD_CTL`, and `PAD_DRV0..2`.
- `_GPIOA` through `_GPIOE`, `NUM_GPIOS`, and `_PIN()` define the S700 pad namespace. Port E has 8 GPIOs, including extra Ethernet RGMII data pins.
- `s700_pads[]` describes all pads exported to pinctrl.
- `enum s700_pinmux_functions` defines mux IDs for NOR, Ethernet, SPI, sensors, UARTs, audio, keypad, JTAG, PWM, SD, I2C, display, NAND, SPDIF, SIRQ, BT, LCD, and reserved slots.
- Mux group arrays bind pads to possible functions and are collected in `s700_groups[]` using `MUX_PG()`, with drive groups using `DRV_PG()`.
- Function group arrays, including `eth_rmii_groups`, `eth_smii_groups`, `bt_groups`, and `sirq*_groups`, are collected in `s700_functions[]`.
- `PAD_ST_CONF()` and `PAD_PULLCTL_CONF()` define per-pad Schmitt and pull bitfields; `s700_padinfo[]` declares which pads expose them.
- `s700_gpio_ports[]` defines five GPIO ports with S700-specific interrupt control, pending, mask, type, and shared-control offsets. A comment notes that `0x24C` is used to make the generic driver handle the port E type register.
- `s700_pad_pinconf_arg2val()` and `s700_pad_pinconf_val2arg()` implement two-state pull-down/pull-up conversion plus boolean Schmitt conversion.
- `s700_pinctrl_data` is the SoC data object passed to the common probe.

## Control flow

`arch_initcall(s700_pinctrl_init)` registers the S700 platform driver. A DT match on `actions,s700-pinctrl` invokes `s700_pinctrl_probe()`, which passes `s700_pinctrl_data` to `owl_pinctrl_probe()`.

The common driver uses the S700 tables to enumerate groups and functions, choose mux options by position within each group's function array, and write MFP register fields. Group pinconf for drive strength is available where `DRV_PG()` entries provide `PAD_DRV` fields. Pad pinconf checks `s700_padinfo[]` for pull or Schmitt support, then calls the S700 converters to translate generic bias or Schmitt arguments into register values.

GPIO control and IRQ dispatch follow the shared OWL path. The S700-specific port table controls how linear GPIO offsets map to ports A-E and how parent IRQs are associated with pending/mask/type registers.

## Dependencies

This file depends on Linux platform driver, OF, module, and pinctrl APIs plus `pinctrl-owl.h`. It depends on the shared `pinctrl-owl.c` implementation for probe, pinmux, pinconf, GPIO, and IRQ runtime behavior. The platform DT must provide compatible `actions,s700-pinctrl`, MMIO, clock, and interrupt resources matching the five port descriptors.

## Integration points

`s700_pinctrl_data` integrates all S700-specific static tables with the common OWL driver. Function names and group names become the external pinctrl interface for board DTS files. GPIO lines are exposed through the shared GPIO chip for the first `NUM_GPIOS` pads. The driver registers at `arch_initcall`, so it is intended to be available before many device drivers request their pins.

## Risks

- S700 function names and enum values include `S700_MUX_ETH_RGMII`/`S700_MUX_ETH_SGMII` while group arrays and names use `eth_rmii`/`eth_smii` terminology; this mismatch is mostly naming, but it can confuse maintenance and DTS review.
- The comment around port E interrupt type register `0x24C` indicates the port table is adapted to fit generic shared logic; changes to common IRQ type handling may regress S700.
- Like S500, S700 only supports pull-down and pull-up conversion, so bus-hold and high-impedance generic bias requests are unsupported.
- SIRQ functions are represented by dummy groups; consumers may be able to select a function name without a meaningful pad mux change.
- Large table consistency is critical: pin IDs, enum IDs, group order, mux field width, and function arrays must stay synchronized.
- GPIO IRQ mapping assumes the number and order of platform IRQ resources correspond to the port table.

## Test/build signals

Build success verifies macro-generated symbols and table references. Runtime validation should include probe with `actions,s700-pinctrl`, pinctrl function/group enumeration, RGMII/SGMII Ethernet mux selection, SD and UART muxing, I2C0-I2C2 pinconf, BT and SIRQ function visibility, drive-strength writes on declared drive groups, pull and Schmitt reads/writes on `s700_padinfo[]` pads, and GPIO/IRQ tests across ports A-E, especially port E.
