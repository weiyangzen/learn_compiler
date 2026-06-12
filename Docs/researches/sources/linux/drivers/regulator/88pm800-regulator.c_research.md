# Research: sources/linux/drivers/regulator/88pm800-regulator.c

## Purpose
`88pm800-regulator.c` registers the Marvell 88PM800 PMIC buck and LDO regulators. It maps chip register addresses, voltage ranges/tables, enable bits, and current limits into regulator framework descriptors.

## Important APIs/Data Structures
- `struct pm800_regulator_info` wraps `struct regulator_desc` plus `max_ua`.
- Macros `PM800_BUCK()` and `PM800_LDO()` generate descriptors for 5 bucks and 19 LDOs.
- Voltage data: linear ranges for bucks and fixed voltage tables for LDO groups.
- Regulator ops: `pm800_volt_range_ops` and `pm800_volt_table_ops` use regmap helpers plus `pm800_get_current_limit()`.
- Probe entry: `pm800_regulator_probe()`.

## Control Flow
Probe obtains the parent MFD chip and optional platform regulator data, validates `num_regulators` when supplied, sets the power-page regmap, and registers each regulator up to `PM800_ID_RG_MAX`. With platform data, entries without init data are skipped; otherwise all descriptors are registered. Each descriptor uses the parent chip regmap for voltage and enable operations.

## Dependencies
The file depends on the 88PM80x MFD core, regmap, regulator framework, optional regulator machine data, and OF regulator matching under the `regulators` node.

## Integration Points
The platform driver name is `88pm80x-regulator`, and the module alias includes `platform:88pm800-regulator`. The regulator Makefile builds it as `88pm800-regulator.o` when `CONFIG_REGULATOR_88PM800` is enabled, which depends on `MFD_88PM800`.

## Risks
The descriptor array assumes enum IDs from the MFD header match array order. Platform-data validation only checks count consistency, not per-index semantic correctness. LDO current limits are static values and do not reflect runtime load changes.

## Test/Build Signals
Build requires `CONFIG_MFD_88PM800` and regulator core. Runtime signals include successful registration of BUCK1-5 and LDO1-19, working regmap selector reads/writes, and current-limit queries returning the descriptor `max_ua`.
