# Research: sources/linux/drivers/regulator/da9052-regulator.c

## Purpose

`da9052-regulator.c` implements regulator support for Dialog DA9052 and DA9053 PMIC variants. It registers four buck regulators and ten LDOs, handles chip-specific voltage ranges and current-limit tables, supports regmap-backed enable/selector operations, and triggers DA9052 DVC activate bits where hardware requires an explicit apply step.

## Important APIs and Data Structures

- `struct da9052_regulator_info` stores the regulator descriptor plus voltage step/min/max metadata and an optional activate bit.
- `struct da9052_regulator` stores the parent `struct da9052`, selected static info, and registered `struct regulator_dev`.
- `da9052_current_limits[3][4]` encodes current-limit choices for DA9052 bucks, DA9053 core buck, and other DA9053 bucks.
- `DA9052_LDO()` and `DA9052_DCDC()` macros construct regulator descriptors with OF match names, `regulators` node, voltage selector and enable registers, masks, IDs, and ops.
- `da9052_regulator_info[]` and `da9053_regulator_info[]` hold chip-specific rail definitions. DA9052 BUCK4 has a special higher-voltage mapping above 3.0 V.
- `da9052_dcdc_ops` adds current-limit callbacks to voltage/enable ops; `da9052_ldo_ops` exposes the voltage/enable subset.

## Control Flow

- Probe allocates `struct da9052_regulator`, gets the parent DA9052 object from the MFD parent, obtains platform data, selects the correct info table using `find_regulator_info(chip_id, cell->id)`, and registers the descriptor with `devm_regulator_register()`.
- `find_regulator_info()` switches on `chip_id`: DA9052 uses the DA9052 table; DA9053 AA/BA/BB/BC use the DA9053 table.
- Voltage listing computes `selector * step + min`, except DA9052 BUCK4 switches to 100 mV steps after `DA9052_BUCK_PERI_REG_MAP_UPTO_3uV` when the selector reaches the 3.0 V region.
- Voltage mapping clamps the requested minimum to the rail minimum, handles the DA9052 BUCK4 3.0 V special region, validates range overlap with `verify_range()`, and confirms the selected voltage is listable.
- Voltage selector writes use `da9052_reg_update()` on `rdev->desc->vsel_reg`/`vsel_mask`. For BUCK1, BUCK2, BUCK3, LDO2, and LDO3, the driver also sets the corresponding bit in `DA9052_SUPPLY_REG` to apply DVC-controlled changes.
- Voltage transition time is reported for those DVC-controlled rails as selector delta times step divided by 6.25 mV/us.
- Current-limit get/set reads or updates the packed fields in `DA9052_BUCKA_REG + offset/2`, selecting even or odd bit positions and the table row based on chip ID and buck ID.
- Driver init registers at `subsys_initcall()`; module exit unregisters the platform driver.

## Dependencies

- DA9052 MFD headers provide chip IDs, register addresses, register update/read APIs, MFD cell IDs, and platform data structures.
- The driver uses platform device infrastructure, regmap-backed regulator helpers, OF match metadata inside descriptors, and optional platform init data.
- The parent DA9052 MFD device must expose `da9052->regmap`, `da9052->dev`, and chip identity.

## Integration Points

- MFD cells identify each regulator through `mfd_get_cell(pdev)->id`; this ID must match descriptor IDs in the selected table.
- `config.regmap = da9052->regmap` lets generic regulator helpers perform enable and voltage selector reads.
- Platform data can supply per-regulator init constraints through `pdata->regulators[cell->id]`.
- Device tree regulator nodes can match descriptor names such as `buck1`, `buck4`, and `ldo10` under a `regulators` node.

## Risks

- Probe dereferences `mfd_get_cell(pdev)` and parent driver data assumptions; malformed MFD setup can fail before graceful validation.
- `verify_range()` only checks overlap with the supported range; the later list-voltage confirmation catches out-of-range selectors but not every possible `max_uV` nuance explicitly.
- DA9052 BUCK4 has non-uniform voltage steps, making generic linear assumptions wrong for that rail.
- Current-limit bit packing depends on platform cell IDs being buck IDs 0 through 3; incorrect IDs would address wrong current-limit fields.
- DVC activation is applied only for a hard-coded subset. Any table changes for DVC rails must update the switch statements.
- Descriptor tables are static const, so runtime mutation is avoided, but errors in macro masks/register offsets affect all chips using those macros.

## Test and Build Signals

- Build signals require DA9052 MFD APIs, regmap, regulator core, OF regulator support, and MFD cell support.
- Probe tests should cover DA9052 and all listed DA9053 chip IDs, invalid chip IDs, invalid regulator cell IDs, and missing platform data.
- Runtime tests should verify enable/disable through regmap helpers, selector get/set, BUCK4 special voltage mapping, DVC activate-bit writes, transition-time reporting, and current-limit get/set for even and odd buck IDs.
- DT/platform integration should confirm `regulators` child matching, constraints application, and correct use of `pdata->regulators[]` when platform data is present.
