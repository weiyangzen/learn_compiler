# Research: sources/linux/drivers/regulator/mc13xxx-regulator-core.c

## Purpose
This file provides shared regulator operations and device-tree parsing helpers for MC13xxx-family PMIC regulator drivers. Chip-specific files such as MC13783 and MC13892 supply descriptor tables while this core handles common enable, fixed-output, selector, and DT mapping behavior.

## Important APIs/Data Structures
The exported operation tables are `mc13xxx_regulator_ops` for selectable-voltage regulators and `mc13xxx_fixed_regulator_ops` for fixed table-backed outputs. Exported helpers include `mc13xxx_fixed_regulator_set_voltage()`, `mc13xxx_get_num_regulators_dt()`, and `mc13xxx_parse_regulators_dt()`. The implementation expects `struct mc13xxx_regulator_priv` and `struct mc13xxx_regulator` definitions from `mc13xxx.h`.

## Control Flow
Common enable, disable, and is-enabled callbacks lock the parent `mc13xxx`, then update or read the regulator's enable register and mask. Voltage selector writes update `vsel_reg` with `vsel_mask`; selector reads fetch the current register value, mask it, and use it as an index into the descriptor voltage table. Fixed-voltage set requests validate that a requested min/max range contains the sole listed voltage. DT helpers count children under the parent `regulators` node, allocate init-data entries, match child node names to descriptor names, and update `priv->num_regulators` to the number parsed.

## Dependencies
This shared code depends on the MC13xxx MFD API, regulator core and machine APIs, OF regulator helpers, platform-device APIs, and the local `mc13xxx.h` contract. It exports symbols for chip-specific regulator modules.

## Integration Points
Chip-specific platform drivers set `platform_set_drvdata()` before calling `mc13xxx_parse_regulators_dt()`, then pass parsed `init_data` and OF nodes to `devm_regulator_register()`. The core's operation tables are referenced by descriptor-construction macros in `mc13xxx.h` and by MC13783/MC13892 descriptor arrays.

## Risks
The selector read path treats masked register bits as a direct voltage-table index, so chip-specific masks and tables must line up exactly. DT parsing returns `NULL` on several error or no-DT paths, causing callers to fall back to platform data; callers must distinguish intended fallback from malformed DT. Unknown DT regulator children are warning-only, which can hide incomplete board descriptions.

## Test/Build Signals
Build signals include successful symbol export/linkage with both MC13783 and MC13892 drivers. Unit-style coverage should exercise range validation for fixed regulators, selector read/write masks, lock/unlock pairing around MC13xxx accesses, DT child counting, unknown DT child handling, and no-DT fallback behavior.
