# Research: sources/linux/drivers/regulator/qcom_spmi-regulator.c

## Purpose

This file implements the Qualcomm SPMI PMIC regulator driver. It discovers SPMI regulator register blocks via PMIC-specific tables, identifies each block's hardware type/subtype/revision, chooses the matching regulator operations and voltage ranges, initializes optional hardware control settings from DT, and registers each regulator with the Linux regulator framework.

## Important APIs/data structures

- `struct spmi_regulator` is the runtime object for each regulator: base address, regmap, descriptor, voltage set points, logical type, load threshold, slew rate, optional OCP IRQ/work state, and list node.
- `struct spmi_voltage_range` and `struct spmi_voltage_set_points` model hardware range selectors, min/max voltage, allowed set-point min/max, and voltage step. `DEFINE_SPMI_SET_POINTS()` creates set-point containers for range arrays.
- `struct spmi_regulator_mapping` maps hardware type, subtype, and digital major revision to a logical type, regulator ops table, voltage set points, and high-power-mode load threshold.
- `struct spmi_regulator_data` maps a PMIC regulator name to base address, supply, optional OCP IRQ name, and optional forced type.
- Low-level helpers `spmi_vreg_read()`, `spmi_vreg_write()`, and `spmi_vreg_update_bits()` wrap regmap access at `vreg->base + offset`.
- Regulator operation tables cover SMPS, LDO, LN LDO, VS, BOOST, FTSMPS, ULT SMPS/LDO, FTSMPS426, HFS430, HFSMPS, and SAW-specialized voltage changes.

## Control flow

`qcom_spmi_regulator_probe()` allocates a list head for registered regulators, gets the parent regmap, obtains PMIC table match data, optionally resolves `qcom,saw-reg`, then iterates each PMIC table entry. For each entry it allocates `spmi_regulator`, assigns the base, regmap, optional OCP IRQ, descriptor enable register, name, supply, OF parse callback, and DT mode map.

`spmi_regulator_match()` reads the hardware revision, type, and subtype registers unless a forced type is supplied, then searches `supported_regulators`. On a match it sets logical type, set points, high-power load threshold, ops, and voltage count. Unsupported regulators are logged and skipped, so probe can still register other table entries.

During registration, `spmi_regulator_of_parse()` reads optional DT configuration, applies defaults for OCP retries, initializes pin-control and soft-start registers, computes slew rate for supported SMPS classes, disables OCP handling for non-VS regulators, requests VS OCP IRQs, and initializes delayed OCP recovery work.

Runtime voltage paths map regulator framework selectors to hardware range and voltage selectors, favor staying in the current range to avoid voltage spikes, and support special encodings for FTSMPS426/HFS430/HFSMPS and ULT low-output SMPS. Mode and load operations update mode registers. VS over-current support can override OCP, track repeated OCP interrupts, and clear OCP immediately or through delayed work.

## Dependencies

The file depends on Linux platform, OF, interrupt, workqueue/devm-helper, regmap, regulator, syscon, SMP callback, and list APIs. It requires the parent PMIC device to provide a regmap. Optional SAW integration uses `syscon_node_to_regmap()` and `smp_call_function_single()` to coordinate CPU-local SAW voltage writes. Regulator helpers provide generic enable/disable/is-enabled behavior through descriptor regmap fields.

## Integration points

The OF match table binds many PMIC compatibles including PM6125, PM660, PM8005, PM8916, PM8941, PM8994, PMA8084, PMP8074, and PMS405. Board DT child nodes match regulator names from the PMIC table. Optional DT properties include `qcom,pin-ctrl-enable`, `qcom,pin-ctrl-hpm`, `qcom,vs-soft-start-strength`, `qcom,ocp-max-retries`, `qcom,ocp-retry-delay`, `qcom,saw-reg`, `qcom,saw-slave`, and `qcom,saw-leader`. Consumers integrate via standard regulator APIs for voltage, mode, load, bypass, pull-down, soft-start, current limit, and over-current protection where supported.

## Risks

The driver is highly table driven; errors in base addresses, forced type values, revision bounds, voltage ranges, or supply names can register incorrect capabilities or skip regulators. `spmi_regulator_find_range()` and several get paths ignore read failures, so invalid hardware state can become `-EINVAL` rather than a transport-specific error. SAW handling uses a global `saw_regmap` and skips `qcom,saw-slave` regulators; multi-instance assumptions should be treated carefully. OCP retry behavior depends on timing thresholds and delayed work; repeated faults can stop retries. Voltage range changes are intentionally avoided when possible because hardware may spike during range changes.

## Test/build signals

Build coverage needs regmap, regulator, syscon, interrupt, and SPMI PMIC parent support. Probe signals include missing parent regmap, unmatched PMIC data, unsupported regulator type/subtype/revision messages, IRQ lookup failures for named OCP lines, and regulator registration failures. Runtime validation should exercise voltage mapping across ranges, single-range and FTSMPS426 encodings, mode and load transitions, pull-down and soft-start DT parsing, VS OCP interrupt recovery, SAW leader voltage writes, and representative PMIC compatible tables.
