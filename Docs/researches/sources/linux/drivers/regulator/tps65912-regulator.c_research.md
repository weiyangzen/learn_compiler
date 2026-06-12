# Research: sources/linux/drivers/regulator/tps65912-regulator.c

## Purpose
This file implements the regulator child driver for TI TPS65912 PMICs. It registers four DCDC regulators and ten LDO regulators using static descriptors and parent regmap access.

## Important APIs and Data Structures
- `TPS65912_REGULATOR()` builds descriptors with OF name, regulator ID, vsel register, enable register, and linear voltage ranges.
- `tps65912_dcdc_ranges` models DCDC voltages from 500 mV in 50 mV steps.
- `tps65912_ldo_ranges` models LDO voltages across three linear ranges from 800 mV to 3.3 V.
- `tps65912_ops_dcdc` and `tps65912_ops_ldo` use generic regmap helpers for enable/status and voltage selector access; LDO ops also provide `map_voltage`.

## Control Flow
`tps65912_regulator_probe()` obtains the parent `struct tps65912`, stores it as platform driver data, prepares regulator config with parent OF node, driver data, and regmap, then registers each descriptor in the static array. Runtime behavior is fully descriptor-driven through regulator core helpers.

## Dependencies
- Parent TPS65912 MFD supplies regmap, device pointer, and platform child creation.
- Regulator framework and OF regulator support.
- Register constants come from `linux/mfd/tps65912.h`.

## Integration Points
- Platform driver name is `tps65912-regulator`.
- Regulator child nodes are expected under `regulators` with names `dcdc1` through `dcdc4` and `ldo1` through `ldo10`.
- The driver sets `config.dev->of_node` to the parent MFD's OF node for regulator child matching.

## Risks
- DCDC ops omit `map_voltage`, so consumers relying on mapping helpers may behave differently from LDO consumers.
- All regulators assume 64 selectors and a BIT(7) enable mask; any variant with different rail layout would need separate descriptors.
- There is no chip ID selection or runtime hardware validation in this file.

## Test and Build Signals
- Build with TPS65912 MFD and regulator support.
- Probe tests should confirm all 14 regulators register.
- Runtime tests should toggle representative DCDC and LDO enables and set voltage selectors.
- Device-tree tests should verify child-name matching under the `regulators` node.
