# Research: sources/linux/drivers/regulator/as3722-regulator.c

## Purpose

`as3722-regulator.c` registers voltage regulators for the AMS AS3722 PMIC. It builds descriptors at probe time from a register lookup table, supports LDO and SD buck variants, current limits, bypass, tracking mode for LDO3, external enable control, and SD fast/normal mode selection.

## Important APIs and Data Structures

- `enum as3722_regulators_id` enumerates SD0-SD6 and LDO0-LDO11 slots.
- `struct as3722_register_mapping` describes each rail's name, supply, voltage register, enable register, control register, mode mask, and sleep-control fields.
- `struct as3722_regulator_config_data` stores matched init data plus `ams,enable-tracking` and `ams,ext-control` policy.
- `struct as3722_regulators` owns generated descriptors and per-rail config for one PMIC instance.
- Ops tables split behavior for LDO0, LDO3, LDO6, generic LDOs, SD0/1/6, and SD2-5, each with external-control variants that omit framework enable/disable ops.

## Control Flow

Probe allocates `struct as3722_regulators`, stores parent `struct as3722`, parses the parent `regulators` node with `of_regulator_match()`, and records per-rail init data and AS3722-specific properties.

For each regulator ID, probe fills a descriptor from `as3722_reg_lookup[]`, then selects ops and voltage/current metadata based on the ID. LDO3 may be put into PMOS tracking mode before registration. SD0 checks `AS3722_FUSE7_REG` to decide whether to expose the low-voltage selector range. Each descriptor is registered with the parent regmap.

If `ams,ext-control` is present, probe enables the regulator in software and programs the selected external enable control through `as3722_extreg_init()`. SD mode get/set reads or updates the rail control register's fast-mode bit.

## Dependencies

- Parent AS3722 MFD state and regmap.
- Device-tree compatible `ams,as3722-regulator` and parent `regulators` child node.
- AS3722 register access helpers `as3722_read()` and `as3722_update_bits()`.
- Regulator OF helpers and regmap-backed regulator operations.

## Integration Points

- Registers platform driver `as3722-regulator`.
- Exposes AS3722 SD and LDO rails with DT child names `sd0` through `ldo11`.
- Consumes DT properties `ams,ext-control` and `ams,enable-tracking`.
- Uses AS3722 fuse state to adapt SD0 voltage range to the silicon configuration.

## Risks

- Descriptor generation relies on exact alignment between enum IDs, lookup table entries, and OF match entries.
- External-control ops omit normal enable/disable callbacks, so consumers cannot directly control those rails through the standard enable path after setup.
- The listed source shows a duplicated line in `as3722_extreg_init()` around error logging, which should be checked by compilation.
- LDO6 bypass uses the same value for `bypass_val_on` and `bypass_val_off` in the shown descriptor setup, which is unusual and merits hardware validation.
- Invalid `ams,ext-control` values only warn and leave the rail without external control.

## Test and Build Signals

- Built as platform driver `as3722-regulator` with OF match `ams,as3722-regulator`.
- Compile checks should catch any duplicated or malformed statement in the error path.
- Runtime validation should cover all regulator IDs, SD0 fuse variants, current-limit tables, LDO3 tracking, LDO6 bypass, external control values 1-3, invalid external-control warnings, and SD fast/normal mode changes.
