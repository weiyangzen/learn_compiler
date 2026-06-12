# Research: sources/linux/drivers/regulator/qcom-labibb-regulator.c

## Purpose
This platform driver manages Qualcomm PMI8998 LAB and IBB regulators. It exposes voltage, current-limit, pull-down, discharge, soft-start, over-current protection, and short-circuit recovery behavior for the paired positive/negative display bias supplies.

## Important APIs/Data Structures
`struct labibb_regulator` holds the copied descriptor, regmap, regulator device, current-limit metadata, delayed recovery work, base address, peripheral type, IRQs, and fault counters. `struct labibb_regulator_data` maps LAB/IBB names to type, base, and template descriptor. `pmi8998_lab_desc` and `pmi8998_ibb_desc` define register-backed regulator behavior. `qcom_labibb_ops` combines generic regmap regulator helpers with custom current-limit, soft-start, and OCP setup callbacks.

## Control Flow
`qcom_labibb_regulator_probe()` gets the parent regmap, iterates LAB and IBB metadata, validates peripheral type, finds child nodes and the required `sc-err` IRQ plus optional `ocp` IRQ, initializes delayed work and current-limit metadata, copies and names the descriptor, registers the regulator, and requests the short-circuit IRQ. OCP setup is invoked later through regulator constraints/API and requests the OCP IRQ. SC and OCP ISRs notify consumers, disable noisy IRQs, and schedule delayed recovery workers. Recovery workers poll status and either re-enable protection/regulators or stop after bounded retries.

## Dependencies
The driver depends on a parent Qualcomm regmap provider, platform device/OF matching, OF IRQ lookup, regulator core, delayed workqueues, and regmap access to LAB/IBB peripheral registers. It uses two child nodes, `lab` and `ibb`, under compatible `qcom,pmi8998-lab-ibb`.

## Integration Points
Child nodes provide regulator constraints and named interrupts `sc-err` and optionally `ocp`. OF properties `qcom,discharge-resistor-kohms` and `qcom,soft-start-us` select table values during regulator OF parsing. Regulator consumers receive `REGULATOR_EVENT_OVER_CURRENT` and `REGULATOR_EVENT_REGULATION_OUT` notifications and may request over-current protection through the regulator API.

## Risks
The code intentionally calls `BUG_ON()` after repeated fatal OCP disable failures, which can panic the kernel. `qcom_labibb_set_ocp()` repeats a comment line and only accepts protection severity with no limit setting or disabling, so unsupported regulator constraints will fail. Probe calls `dev_err_probe(vreg->dev, ...)` before `vreg` is allocated in one missing-SC-IRQ path, which is a serious null pointer risk. The LAB/IBB recovery logic assumes fixed PMI8998 base offsets and paired peripheral behavior.

## Test/Build Signals
Build with OF, REGMAP, REGULATOR, IRQ, and workqueue support. Runtime tests should include peripheral type validation, registration of both LAB and IBB, required SC IRQ failure handling, optional OCP IRQ setup through regulator constraints, current-limit set/get for LAB and IBB ranges, soft-start/discharge property parsing, and simulated SC/OCP recovery paths.
