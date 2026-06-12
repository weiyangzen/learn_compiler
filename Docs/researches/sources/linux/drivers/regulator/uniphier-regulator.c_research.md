# Research: sources/linux/drivers/regulator/uniphier-regulator.c

## Purpose
This file implements a simple MMIO-backed regulator controller for Socionext UniPhier USB3 VBUS rails. It controls a VBUS enable bit while managing the clocks and reset lines needed to access the USB3 regulator block.

## Important APIs and Data Structures
- `struct uniphier_regulator_soc_data` describes SoC-specific clock names, reset names, regulator descriptor, and regmap configuration.
- `struct uniphier_regulator_priv` stores bulk clock data, reset handles, and the selected SoC data.
- `uniphier_usb3_regulator_desc` defines a `vbus` voltage regulator with regmap enable and disable values.
- `uniphier_regulator_match[]` maps UniPhier compatible strings to the Pro4/Pro5 or PXS2/LD20/PXS3/NX1 clock/reset layout.

## Control Flow
Probe obtains the SoC data from the OF match table, maps the MMIO resource, fills bulk clock IDs, gets shared reset controls, enables clocks, and deasserts resets. It then creates a regmap over the MMIO region, parses regulator init data, registers the VBUS regulator, and stores private data.

If any post-clock setup step fails, probe asserts any deasserted resets and disables clocks. Remove asserts all resets and disables the bulk clocks.

## Dependencies
- Platform MMIO resource for the regulator register block.
- Clock and reset providers matching the SoC-specific names.
- Regmap MMIO support and regulator regmap helpers.
- Device tree compatibles under `uniphier_regulator_match[]`.

## Integration Points
- Consumers see the regulator as `vbus` through the regulator framework.
- The platform driver binds as `uniphier-regulator`.
- The same descriptor is reused across supported UniPhier SoCs; only clock/reset naming varies.
- Reset controls are shared, which allows coexistence with other USB3 controller pieces.

## Risks
- The enable mask writes both `USB3VBUS_REG_EN` and `USB3VBUS_REG`; incorrect hardware interpretation could affect adjacent controller state.
- Failure unwind depends on `nr` reflecting the count of deasserted resets.
- Shared resets mean this driver's remove path may assert resets that other users still depend on if device lifetime is not coordinated.
- The descriptor has no voltage selection or status beyond enable state.

## Test and Build Signals
- Build requires clock, reset, regmap MMIO, OF, and regulator framework support.
- Probe tests should cover Pro4/Pro5 two-clock layouts and PXS2-style one-clock layouts.
- Runtime tests should verify VBUS enable/disable writes and clean reset/clock unwinding on probe failure.
- Device tree validation should ensure compatible strings provide the matching clock and reset names.
