# Research: sources/linux/drivers/regulator/max77693-regulator.c

## Purpose
This platform driver exposes regulator functions for MAX77693 and MAX77843 MFD devices, including safeout regulators and charger current control.

## Important APIs/data structures
`enum max77843_regulator_type` distinguishes safeout and charger regulator types. `struct chg_reg_data` describes charger current register, mask, step, and minimum selector. `max77693_supported_regulators[]` and `max77843_supported_regulators[]` hold device-specific descriptor sets. Safeout regulators use fixed voltage tables; charger ops implement get/set current limit.

## Control flow
`max77693_pmic_probe()` reads the platform ID's device type, retrieves the parent `max77693_dev`, chooses descriptors and charger data, selects the correct regmap for each regulator via `max77693_get_regmap()`, and registers all regulators. Charger current callbacks read or write the linear charger-current selector register.

## Dependencies
The file depends on the MAX77693/MAX77843 MFD parent, its PMIC and charger regmaps, platform IDs, and regulator framework. It registers at `subsys_initcall()` instead of `module_platform_driver()`.

## Integration points
Platform IDs are `max77693-pmic` and `max77843-regulator`. Safeout regulators integrate through the PMIC regmap, while charger current limiting integrates through the charger regmap.

## Risks
Using the wrong regmap for a descriptor would target unrelated PMIC/charger registers, so the ID/type mapping is a key maintenance point. Charger current selectors enforce a minimum selector and step table; unsupported current requests may not map intuitively. The driver has no OF match table of its own and relies on MFD platform-device creation.

## Test/build signals
Build with MAX77693/MAX77843 MFD headers and regulator support. Runtime validation should show safeout rails and charger current regulator registration for the selected chip, plus correct current-limit round trips through the charger register.
