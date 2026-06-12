# Research: sources/linux/drivers/regulator/qcom-rpmh-regulator.c

## Purpose

This file implements the Qualcomm RPMh regulator platform driver. It registers regulator devices described by Qualcomm RPMh PMIC devicetree nodes and sends enable, voltage, mode, and bypass votes to RPMh resources. The supported hardware families are table driven, covering many PMIC compatibles such as PM8998, PM8150, PM8350, PM8550, PMX-series, PMR-series, PM660, and related variants.

## Important APIs/data structures

- `struct rpmh_vreg` is the runtime per-regulator state: RPMh device handle, RPMh resource address, regulator descriptor, hardware data pointer, cached enabled state, voltage selector, mode, bypass state, and `qcom,always-wait-for-ack` behavior.
- `struct rpmh_vreg_hw_data` describes one regulator hardware class: RPMh accelerator type (`VRM` or `XOB`), `regulator_ops`, linear voltage ranges, high-power load threshold, PMIC mode map, and DT mode mapping callback.
- `struct rpmh_vreg_init_data` binds a DT child name to a regulator hardware type, PMIC index, supply name, and `rpmh_vreg_hw_data`.
- `rpmh_regulator_send_request()` chooses `rpmh_write()` or `rpmh_write_async()` for `RPMH_ACTIVE_ONLY_STATE`, based on whether the vote must wait for acknowledgement.
- Regulator callbacks include `rpmh_regulator_enable()`, `rpmh_regulator_disable()`, `rpmh_regulator_vrm_set_voltage_sel()`, `rpmh_regulator_vrm_set_mode()`, `rpmh_regulator_vrm_set_bypass()`, and `rpmh_regulator_vrm_get_optimum_mode()`.
- Hardware tables such as `pmic4_pldo`, `pmic5_ftsmps510`, `pmic5_bob`, and `pmic5_pldo530_mvp600` define ranges and mode maps. PMIC tables built with `RPMH_VREG()` enumerate the regulators exported for each compatible.

## Control flow

`rpmh_regulator_probe()` obtains the matched PMIC regulator table with `of_device_get_match_data()`, requires the parent node's `qcom,pmic-id`, and walks each available child node. Each child gets a devm-allocated `rpmh_vreg` initialized by `rpmh_regulator_init_vreg()`.

Initialization matches the child node name against the PMIC table, constructs the RPMh resource name from the PMIC id, hardware type, and index, then resolves the RPMh address through `cmd_db_read_addr()`. It fills the regulator descriptor with supply, linear voltage ranges, operations, owner, type, and `of_map_mode`, reads regulator constraints with `of_get_regulator_init_data()`, handles fixed-voltage XOB switches, and registers the regulator via `devm_regulator_register()`.

At runtime, voltage selections are converted to millivolts and written to the VRM voltage offset. Enable writes go to the common enable offset and wait for acknowledgement when enabling. If a voltage selector was cached before the enabled state was known, enable/disable first emits the voltage write synchronously. Mode and bypass changes write the VRM mode offset using the appropriate PMIC generation's mode encoding.

## Dependencies

The file depends on the Linux regulator core, platform driver and OF APIs, `soc/qcom/cmd-db.h` for resource address lookup, and `soc/qcom/rpmh.h` for RPMh write transport. It also uses Qualcomm RPMh regulator DT binding values from `dt-bindings/regulator/qcom,rpmh-regulator.h` and regulator helpers such as `regulator_list_voltage_linear_range()`.

## Integration points

The driver is bound through the `rpmh_regulator_match_table` OF compatibles and registered as platform driver `qcom-rpmh-regulator`. It integrates with board DT through child regulator node names, constraints, `qcom,pmic-id`, optional `qcom,always-wait-for-ack`, and supply names. Consumers interact through the regulator framework; RPMh receives active-state votes for hardware resources discovered through command DB.

## Risks

Resource naming is sensitive to `qcom,pmic-id`, PMIC index, and the alternate `_E` naming format; a mismatch causes `cmd_db_read_addr()` failure. The cached initial states use sentinel errors (`-EINVAL`, `-ENOTRECOVERABLE`), so changes to first-use ordering can break voltage-before-enable behavior. Mode tables differ across PMIC generations, especially PMIC530 and BOB pass-through modes, and incorrect mapping can select an invalid hardware state. Async RPMh writes are used for some lower-power transitions, so callers relying on immediate hardware completion must opt into acknowledgement.

## Test/build signals

Build coverage comes from compiling this platform driver with the regulator, RPMh, and command DB support enabled. Runtime probe success requires a valid compatible, child regulator nodes matching the PMIC table, a valid `qcom,pmic-id`, command DB resources, and regulator constraints. Useful runtime signals are probe errors for unknown child nodes, missing command DB addresses, and `devm_regulator_register()` failures; functional testing should exercise enable/disable, voltage selector changes, DT mode mapping, load-based optimum mode, and BOB bypass paths.
