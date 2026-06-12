# Research: sources/linux/drivers/regulator/hi6421v600-regulator.c

## Purpose
This platform driver registers known Hi6421V600 SPMI LDO regulators. It supports table-based voltage selection, serialized enable sequencing, idle ECO mode, and load-based optimum-mode selection for rails with ECO capability.

## Important APIs/Data Structures
`struct hi6421_spmi_reg_priv` stores the shared enable mutex. `struct hi6421_spmi_reg_info` embeds the regulator descriptor plus `eco_mode_mask` and `eco_uA`. `HI6421V600_LDO()` defines voltage tables, enable/select registers, delays, and ECO thresholds for LDO3, LDO4, LDO9, LDO15, LDO16, LDO17, LDO33, and LDO34.

## Control Flow
`hi6421_spmi_regulator_probe()` obtains the parent regmap through `dev_get_drvdata()`, allocates private state, initializes the mutex, and registers each descriptor. Enables lock the mutex, set the enable bit, sleep for the rail's off/on delay, and unlock. Mode callbacks update ECO bits when supported; optimum-mode returns IDLE only when load is at or below the configured threshold.

## Dependencies
The driver depends on the Hi6421 SPMI core creating the child device and storing a regmap in parent drvdata. It uses regulator core regmap helpers, platform ID `"hi6421v600-regulator"`, and OF regulator nodes.

## Integration Points
The file integrates with SPMI-backed HiSilicon PMIC register access rather than the older Hi6421 MFD object. Consumers use normal regulator APIs; board data controls constraints through matching regulator node names.

## Risks
The enable path serializes power-up but always sleeps after the write even if `regmap_update_bits()` failed. Mode get ignores read errors. ECO mode requests are rejected for rails with zero `eco_mode_mask`, so consumer constraints must not assume every LDO supports idle.

## Test/Build Signals
Build requires SPMI, regmap, and regulator framework support. Runtime checks should verify parent drvdata is present, all eight regulators register, enables are serialized, voltage table boundaries are correct, and ECO mode is accepted only on configured rails.
