# Research: sources/linux/drivers/regulator/max8997-regulator.c

## Purpose
This file implements the regulator child driver for the Maxim MAX8997/MAX8966 PMIC family. It exposes the PMIC's LDOs, bucks, fixed outputs, safeout rails, charger CV, charger current, and topoff current through the Linux regulator framework, while using the parent MFD device for I2C register access and platform or device-tree regulator configuration.

## Important APIs/Data Structures
`struct max8997_data` is the driver-private state, holding the parent `max8997_dev`, regulator count, DVS GPIO state for BUCK1/2/5, cached selector arrays, ramp delay, and side-effect policy. `struct voltage_map_desc` describes linear selector ranges for LDOs, bucks, charger current, and topoff current. `reg_voltage_map[]` maps MAX8997 regulator IDs to those voltage/current ranges. The main regulator operation tables are `max8997_ldo_ops`, `max8997_buck_ops`, `max8997_fixedvolt_ops`, `max8997_safeout_ops`, `max8997_fixedstate_ops`, `max8997_charger_ops`, and `max8997_charger_fixedstate_ops`. `regulators[]` contains one `regulator_desc` for each exported rail.

## Control Flow
`max8997_pmic_probe()` obtains parent MFD data, optionally parses DT with `max8997_pmic_dt_parse_pdata()`, allocates `max8997_data`, converts configured DVS voltages to selectors, preloads all BUCK1/2/5 DVS registers with maximum safe values before writing final values, requests the three optional DVS GPIOs, configures buck DVS-control bits and ramp defaults, then registers only the regulators listed in platform data. Runtime regulator callbacks first translate each regulator ID into the correct enable or voltage register, then use parent helper functions such as `max8997_read_reg()`, `max8997_write_reg()`, and `max8997_update_reg()`. BUCK voltage changes may route through GPIO DVS slots, with `max8997_assess_side_effect()` checking coupled BUCK1/2/5 behavior unless explicitly ignored.

## Dependencies
The driver depends on the regulator core, platform-driver core, GPIO descriptor APIs, OF regulator helpers, and MAX8997 MFD headers/private helpers. It relies on parent-provided `struct max8997_dev`, `struct max8997_platform_data`, regulator ID constants, register constants, and low-level I2C update helpers.

## Integration Points
It binds as platform device `max8997-pmic`, registered from `subsys_initcall()`. DT integration expects a PMIC node with a `regulators` child and optional MAX8997-specific properties for BUCK1/2/5 GPIO DVS, default DVS index, side-effect policy, and DVS voltage arrays. Regulator consumers bind through names in `regulators[]`, and the driver passes `config.of_node`, `config.init_data`, and `config.driver_data` into `devm_regulator_register()`.

## Risks
The DVS path is stateful and coupled: changing one GPIO-selected selector can alter multiple BUCK rails, so incorrect side-effect configuration can produce invalid voltage transitions. The probe path writes DVS registers before regulator registration, so failed voltage conversion aborts early but partial hardware writes may already have happened. Device-tree parsing requires BUCK voltage arrays even when only one selector is used. Several callbacks return raw positive bit values for enabled state, which is accepted by regulator core conventions but should be preserved intentionally.

## Test/Build Signals
Build coverage needs `CONFIG_MFD_MAX8997`, regulator, GPIO descriptor, and OF support combinations. Probe testing should cover platform-data and DT configurations, with and without GPIO DVS, invalid default indices, missing voltage arrays, and charger/current regulators. Runtime tests should exercise BUCK1/2/5 side-effect rejection, safeout voltage table selection, charger CV/current limit selectors, and suspend-disable behavior.
