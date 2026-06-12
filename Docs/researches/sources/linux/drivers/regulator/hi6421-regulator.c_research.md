# Research: sources/linux/drivers/regulator/hi6421-regulator.c

## Purpose
This platform driver registers the HiSilicon Hi6421 PMIC regulator set, covering 21 LDOs, one audio LDO, and six BUCK regulators. It translates static voltage tables and register layouts into regulator descriptors and adds Hi6421-specific serialized enable and ECO/sleep mode handling.

## Important APIs/Data Structures
The central data type is `struct hi6421_regulator_info`, embedding a `struct regulator_desc` plus `mode_mask` and `eco_microamp`. `struct hi6421_regulator_pdata` owns a mutex used by all registered regulators. Descriptor macros `HI6421_LDO`, `HI6421_LDO_LINEAR`, `HI6421_LDO_LINEAR_RANGE`, `HI6421_BUCK012`, and `HI6421_BUCK345` populate register addresses via `HI6421_REG_TO_BUS_ADDR()`.

## Control Flow
`hi6421_regulator_probe()` obtains the parent `struct hi6421_pmic`, allocates shared private data, initializes the enable mutex, then registers every descriptor from `hi6421_regulator_info`. Enable calls are routed through `hi6421_regulator_enable()`, which locks around `regulator_enable_regmap()` to avoid simultaneous power-up. Mode callbacks read or update the enable register mode bits.

## Dependencies
The file depends on the Hi6421 MFD parent for `pmic->regmap`, platform-device binding `"hi6421-regulator"`, OF regulator nodes under `"regulators"`, and core regulator regmap helpers.

## Integration Points
Consumers interact through normal regulator framework operations. The parent MFD must expose drvdata before probe. Device-tree names such as `hi6421_vout0` and `hi6421_buck0` must match descriptor `of_match` entries.

## Risks
`hi6421_regulator_enable()` ignores the return value from `regulator_enable_regmap()` and returns zero, which can hide failed enable writes. Mode setters ignore `regmap_update_bits()` return values. The serialized enable mutex is important because hardware documentation warns against enabling multiple rails at once.

## Test/Build Signals
Build requires the Hi6421 PMIC headers and regulator framework. Useful runtime signals are registration of all 28 regulators, correct sysfs/debugfs state transitions, no concurrent enable failures under load, and correct idle/standby mode behavior for LDO and BUCK rails.
