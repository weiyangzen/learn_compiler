# Research: sources/linux/drivers/regulator/88pm886-regulator.c

## Purpose
`88pm886-regulator.c` implements the Marvell 88PM886 PMIC regulator driver. It exposes 16 LDOs and 5 buck regulators through a secondary I2C page and standard regulator regmap helpers.

## Important APIs/Data Structures
- `pm886_regulator_regmap_config` defines 8-bit register/value access up to `PM886_REG_BUCK5_VOUT`.
- Ops: `pm886_ldo_ops` uses voltage tables; `pm886_buck_ops` uses linear ranges.
- Voltage data: three LDO voltage tables and two buck linear-range arrays.
- `pm886_regulators[]` contains all regulator descriptors with names, OF matches, enable registers/masks, and selector registers/masks.
- Probe entry: `pm886_regulator_probe()`.

## Control Flow
Probe obtains the parent `pm886_chip`, creates a dummy I2C client at the regulators page offset, initializes a regmap for that page, and registers every descriptor in `pm886_regulators[]`. Each registration uses the parent device as `rcfg.dev` and the regulators-page regmap for register operations.

## Dependencies
The file depends on the 88PM886 MFD header and parent chip, I2C dummy device support, regmap-I2C, and regulator core.

## Integration Points
The platform driver matches `88pm886-regulator`; Kconfig `REGULATOR_88PM886` depends on `MFD_88PM886_PMIC`, and the Makefile builds `88pm886-regulator.o`. Device-tree regulator children match names like `ldo1` and `buck1` under `regulators`.

## Risks
The descriptor array has no explicit `.id` fields, so consumers relying on numeric IDs rather than names/OF matching would have limited support. The probe creates an extra I2C client derived from parent address plus `PM886_PAGE_OFFSET_REGULATORS`; wrong MFD address data would break all regulator access.

## Test/Build Signals
Build requires the PM886 MFD configuration and regulator core. Runtime signals include successful dummy I2C/regmap initialization, registration of 21 regulators, and working voltage/enable operations through regmap.
