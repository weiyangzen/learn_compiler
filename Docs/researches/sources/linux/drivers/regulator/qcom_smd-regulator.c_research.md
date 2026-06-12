# Research: sources/linux/drivers/regulator/qcom_smd-regulator.c

## Purpose

This file implements the Qualcomm SMD RPM regulator driver. It registers regulators for SMD-RPM managed PMICs and sends active-state key/value requests for enable, voltage, and load through the Qualcomm SMD RPM transport.

## Important APIs/data structures

- `struct qcom_rpm_reg` stores per-regulator state: device, SMD RPM resource type and id, regulator descriptor, cached enable state, voltage, load, and dirty flags for enable, voltage, and load.
- `struct rpm_regulator_req` is the packed SMD RPM request entry with little-endian `key`, byte count, and value.
- RPM request keys are `RPM_KEY_SWEN` for switch enable, `RPM_KEY_UV` for voltage in microvolts, and `RPM_KEY_MA` for load in milliamps.
- `rpm_reg_write_active()` builds a compact request array containing only dirty fields and sends it with `qcom_rpm_smd_write()`.
- Operation sets include `rpm_smps_ldo_ops`, `rpm_smps_ldo_ops_fixed`, `rpm_switch_ops`, `rpm_bob_ops`, and `rpm_mp5496_ops`.
- `struct rpm_regulator_data` maps child node names to SMD RPM resource type/id, descriptor template, and supply. Large tables cover PM2250, PM6125, PM660/PM660L, PM8226, PM8841, PM8909, PM8916, PM8937, PM8941, PM8950, PM8953, PM8994, PM8998, PMA8084, PMI8994, PMI8998, PMR735A, PMS405, and MP5496.

## Control flow

`rpm_reg_probe()` retrieves the parent `struct qcom_smd_rpm`, enforces that all instances use the same global `smd_vreg_rpm`, obtains the matched PMIC regulator table, and walks available child nodes. Each child allocates a fresh `qcom_rpm_reg` and calls `rpm_regulator_init_vreg()`.

`rpm_regulator_init_vreg()` matches the child node name to the PMIC table, copies the descriptor template, fills runtime resource type/id, descriptor name, supply, owner, type, and OF match string, then registers the regulator with `devm_regulator_register()`.

Runtime state changes update cached state first and set the corresponding dirty flag. `rpm_reg_write_active()` emits dirty enable requests unconditionally, but emits voltage and load requests only when the regulator is enabled. On successful write, dirty flags are cleared. On failed enable, disable, voltage, or load operations, the changed cached value is rolled back.

## Dependencies

The driver depends on the regulator core, OF/platform infrastructure, and `linux/soc/qcom/smd-rpm.h`. The transport is `qcom_rpm_smd_write()` targeting `QCOM_SMD_RPM_ACTIVE_STATE`. The file relies on regulator helper operations for linear range voltage listing and uses many SMD RPM resource constants for PMIC table entries.

## Integration points

The `rpm_of_match` table binds compatibles such as `qcom,rpm-pm8916-regulators`, `qcom,rpm-pm8998-regulators`, and `qcom,rpm-pmr735a-regulators` to PMIC-specific regulator maps. Board DT child node names must match the table names. Consumers use normal regulator APIs; the driver translates these into SMD RPM key/value votes. The parent device must expose the SMD RPM handle through driver data.

## Risks

The global `smd_vreg_rpm` permits only one SMD RPM instance and returns `RPM mismatch` if another parent handle appears. Dirty-state handling depends on write success clearing all flags, so partial transport semantics would be problematic, although this file treats each SMD write as atomic. Voltage and load updates are suppressed while disabled and emitted later only if their dirty flags remain set. Descriptor tables are extensive and easy to regress when adding PMIC variants, especially fixed-voltage descriptors and supply names.

## Test/build signals

Build requires SMD RPM and regulator support. Probe-time signals include missing parent RPM handle, RPM mismatch, unknown child regulator nodes, and `devm_regulator_register()` failures. Runtime testing should verify enable/disable rollback on transport error, voltage and load dirty-flag behavior while disabled, fixed descriptor behavior, switch-only regulators, BOB regulators, and representative PMIC compatible tables.
