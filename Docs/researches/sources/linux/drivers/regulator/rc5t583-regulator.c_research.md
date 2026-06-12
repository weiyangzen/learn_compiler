# Research: sources/linux/drivers/regulator/rc5t583-regulator.c

## Purpose

This file implements regulator support for the Ricoh RC5T583 PMIC. It registers DC and LDO regulator descriptors using the parent MFD regmap and platform data for regulator constraints and external power/deepsleep configuration.

## Important APIs/data structures

- `struct rc5t583_regulator_info` stores per-regulator metadata: deepsleep id, discharge register/bit, deepsleep register, enable slew estimate, and embedded `regulator_desc`.
- `rc5t583_regulator_enable_time()` computes enable time from the current voltage selector and the regulator-specific `enable_uv_per_us`.
- `rc5t583_ops` uses generic regmap helpers for enable, disable, voltage get/set/list/map, voltage transition time, and custom enable-time calculation.
- `RC5T583_REG()` builds descriptor entries for DC0-DC3 and LDO0-LDO9, including voltage range, selector register/mask, enable register/mask, and ramp delay.

## Control flow

`rc5t583_regulator_probe()` gets the parent `struct rc5t583` from the parent device, then reads platform data from the parent PMIC device. If platform data is absent, probe fails. It iterates `RC5T583_REGULATOR_MAX`, optionally configures external power/deepsleep control with `rc5t583_ext_power_req_config()`, warns but continues on that configuration failure, then registers each regulator through `devm_regulator_register()` with platform-provided init data, driver data, and parent regmap.

Driver registration uses `subsys_initcall()` for early platform driver registration and `module_exit()` for unregister.

## Dependencies

The driver depends on the RC5T583 MFD header and parent regmap, platform device APIs, regulator core, and machine constraints via platform data. It uses the parent MFD helper `rc5t583_ext_power_req_config()` for deepsleep/external-power slots.

## Integration points

The platform driver name is `rc5t583-regulator`, with module alias `platform:rc5t583-regulator`. The parent MFD must provide `struct rc5t583`, regmap, and `struct rc5t583_platform_data`. Regulator constraints come from `pdata->reg_init_data[id]`, and deepsleep control comes from `pdata->regulator_ext_pwr_control[id]` and `pdata->regulator_deepsleep_slot[id]`.

## Risks

This driver is platform-data based rather than OF-parsed, so missing platform data prevents all regulator registration. External power control failures are only warnings, which can leave deepsleep behavior different from platform expectations while still allowing normal regulator registration. Enable-time calculation assumes the current selector can be read and converted to a voltage; invalid selectors could distort timing. Discharge fields are stored in `rc5t583_regulator_info` but are not actively used by the ops in this file.

## Test/build signals

Build requires the RC5T583 MFD definitions and regulator framework. Probe failures include missing platform data and any `devm_regulator_register()` failure. Runtime testing should verify all DC/LDO descriptors, selector ranges, enable masks, platform init data application, enable-time estimates, voltage transition timing, and warning-only behavior for failed external power configuration.
