# Research: sources/linux/drivers/regulator/sun20i-regulator.c

## Purpose
This file implements the Allwinner D1 internal system LDO regulator driver. It exposes two internal LDOs, `ldoa` and `ldob`, whose voltage selectors live in a shared system-control register and use a repeating fractional step.

## Important APIs and Data Structures
`struct sun20i_regulator_data` stores a descriptor array and count for a compatible variant. `sun20i_d1_system_ldo_list_voltage()` is a custom voltage listing function that rounds the non-integral 13.333 mV step. `sun20i_d1_system_ldo_descs` describes `ldoa` and `ldob`, using different selector masks within `SUN20I_SYS_LDO_CTRL_REG`.

## Control Flow
Probe obtains variant data from OF match data, retrieves the parent system-control regmap either through `syscon_node_to_regmap()` or `dev_get_regmap()` fallback, prepares a regulator config, and registers each descriptor. Voltage selection and readback use generic regmap helpers, while voltage listing uses the custom rounding function.

## Dependencies
The driver depends on platform devices, OF match data, syscon/regmap access from the parent node, and the regulator framework. It supports compatible `allwinner,sun20i-d1-system-ldos`.

## Integration Points
The parent system-control device supplies the shared regmap. Device-tree regulator nodes match `ldoa` and `ldob`, both supplied by `ldo-in`. The fallback regmap path preserves compatibility with older device-tree layouts where the parent is not compatible with `syscon`.

## Risks
The custom voltage rounding is subtle and must stay synchronized with hardware selector encoding. Both regulators share one control register, so mask correctness is essential. If neither syscon nor parent regmap lookup works, probe defers rather than failing permanently.

## Test and Build Signals
Build should include syscon, regmap, OF, platform, and regulator support. Runtime validation should test both regmap lookup paths, registration of both LDOs, voltage listing at selector boundaries, selector programming for the low and high byte fields, and mapping behavior using `regulator_map_voltage_ascend`.
