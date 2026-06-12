# Research: sources/linux/drivers/regulator/max14577-regulator.c

## Purpose
This platform driver exposes regulators for Maxim MAX14577 and MAX77836 MFD devices. MAX14577 provides SAFEOUT voltage and CHARGER current regulation; MAX77836 additionally provides two LDO voltage regulators on a separate PMIC regmap.

## Important APIs/Data Structures
Descriptor macros define `MAX14577_SAFEOUT_REG`, `MAX14577_CHARGER_REG`, and `MAX77836_LDO_REG(num)`. `max14577_supported_regulators[]` and `max77836_supported_regulators[]` select descriptor sets by device type. `max14577_get_regmap()` routes SAFEOUT/charger to the main regmap and MAX77836 LDOs to `regmap_pmic`.

## Control Flow
Probe reads the parent `struct max14577`, picks the descriptor array for the detected device type, optionally applies platform init data and OF nodes, selects the correct regmap per regulator, and registers every descriptor. Charger current-limit operations calculate or decode register fields using shared Maxim charger-current helpers.

## Dependencies
The driver depends on MAX14577 MFD private/public headers, regulator OF/platform data, platform IDs `"max14577-regulator"` and `"max77836-regulator"`, and charger-current helper data from the MFD layer.

## Integration Points
It is a child of the Maxim MFD and uses device type to choose both descriptors and current-limit tables. MAX77836 has regulators split across I2C slave/regmap domains.

## Risks
`max14577_reg_is_enabled()` does not check read errors before inspecting status bits. Platform data indexing must match descriptor IDs. The init routine uses `BUILD_BUG_ON()` to enforce descriptor counts and voltage range consistency.

## Test/Build Signals
Build requires Maxim MFD headers and should exercise the compile-time assertions. Runtime validation should cover both device types, charger current min/high ranges, SAFEOUT enable, MAX77836 LDO voltage selection, and correct regmap routing for LDO versus charger/SAFEOUT accesses.
