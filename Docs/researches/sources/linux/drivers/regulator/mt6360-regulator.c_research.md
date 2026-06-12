# Research: sources/linux/drivers/regulator/mt6360-regulator.c

## Purpose

This driver registers MT6360 buck and LDO regulators and wires regulator fault interrupts to regulator core notifications. It covers two buck regulators and six LDOs using a compact descriptor table with shared mode, voltage, status, and IRQ handling.

## Important APIs and Data Structures

- `enum MT6360_REGULATOR_*` defines the descriptor IDs for BUCK1, BUCK2, LDO6, LDO7, LDO1, LDO2, LDO3, and LDO5.
- `struct mt6360_regulator_desc` embeds `struct regulator_desc` and adds mode, state, and IRQ-table metadata.
- `struct mt6360_irq_mapping` maps named platform IRQs to event handlers.
- `mt6360_regulator_ops` provides regmap-backed voltage, enable, mode, and status callbacks.
- `MT6360_REGULATOR_DESC()` instantiates each regulator descriptor with OF match name, supply name, voltage ranges, register fields, and interrupt mapping.

## Control Flow

`mt6360_regulator_probe()` allocates private data, gets the parent regmap with `dev_get_regmap()`, registers every descriptor via `devm_regulator_register()`, then calls `mt6360_regulator_irq_register()` for each rail. IRQ registration looks up each named platform IRQ and requests a threaded handler. Fault handlers translate PMIC events into regulator notifications: power-good failure, over-current, over-voltage/regulation-out, and under-voltage. Mode set/get convert between Linux regulator modes and MT6360 hardware opmodes in the descriptor's mode field.

## Dependencies

The driver depends on a parent MFD or platform device that exposes a regmap and named IRQ resources. It includes DT binding constants from `dt-bindings/regulator/mediatek,mt6360-regulator.h` and relies on standard regulator framework helpers for voltage selection, enablement, and OF mode mapping.

## Integration Points

The platform driver binds as `mt6360-regulator`. Device-tree child regulators are expected under a node named `regulator` and match strings such as `buck1`, `ldo6`, and `ldo5`. Parent interrupt resources must use names like `buck1_oc_evt` and `ldo5_pgb_evt`; missing names abort probe because IRQ registration returns the lookup error.

## Risks

IRQ registration is all-or-nothing, so a missing optional-looking IRQ name prevents all regulators from probing. The descriptor casts `rdev->desc` back to `struct mt6360_regulator_desc`, which requires the embedded descriptor to remain the first field and descriptors to remain static. Mode decoding returns `-EINVAL` from an unsigned callback on unexpected hardware values, matching regulator callback conventions but worth checking in callers. Voltage ranges contain repeated plateau ranges, so table maintenance errors can silently expose invalid selector behavior.

## Test and Build Signals

Build should validate the MT6360 DT binding constants and regulator core APIs. Probe testing should verify parent regmap availability, registration of all eight rails, and successful request of every named IRQ. Runtime tests should cover voltage selector read/write, status reads from `state_reg`, OF initial/allowed mode mapping, and notifier delivery for all four event handler classes.
