# Research: sources/linux/drivers/regulator/mt6311-regulator.c

## Purpose
This file implements an I2C regulator driver for the MediaTek MT6311 PMIC. It exposes a DVFS buck and a bias LDO through the regulator framework using regmap-backed register access.

## Important APIs/Data Structures
`mt6311_regmap_config` defines 8-bit register and value access with a maximum register from the MT6311 header. `mt6311_buck_ops` uses generic regmap enable, voltage selector, and linear-voltage listing helpers. `mt6311_ldo_ops` exposes only enable/disable/is_enabled for the fixed LDO. `MT6311_BUCK` and `MT6311_LDO` macros build descriptors in `mt6311_regulators[]`. Voltage constants define the buck's 600 mV to 1.39375 V linear selector range.

## Control Flow
`mt6311_i2c_probe()` initializes an I2C regmap, reads `MT6311_SWCID`, rejects unsupported chip IDs, then registers all descriptors with the same regmap. Runtime operations are delegated to generic regulator regmap helpers using descriptor enable and selector fields from the macros.

## Dependencies
The driver depends on I2C, regmap, regulator core, OF matching, MediaTek MT6311 public ID definitions, and local register definitions from `mt6311-regulator.h`.

## Integration Points
It binds I2C ID `mt6311` and OF compatible `mediatek,mt6311-regulator`. The regulator driver name is `mt6311`, with asynchronous probe. Consumers bind to descriptor names derived from the public MT6311 regulator IDs.

## Risks
The driver supports only known SWCID values; new revisions require explicit acceptance. Because all runtime operations use generic helpers, descriptor masks/registers must exactly match hardware. The LDO has no voltage operations, so consumers must treat it as a fixed controllable rail.

## Test/Build Signals
Build should cover I2C, OF, regmap, and regulator configurations. Probe tests should include supported and unsupported SWCID values, regmap read failure, and registration failure. Runtime tests should verify buck voltage selector boundaries, enable/disable for both regulators, and DT/I2C matching.
