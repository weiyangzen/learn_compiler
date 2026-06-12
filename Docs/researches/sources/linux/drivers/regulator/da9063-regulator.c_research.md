# Research: sources/linux/drivers/regulator/da9063-regulator.c

## Purpose

`da9063-regulator.c` is the platform regulator driver for DA9063 and DA9063L PMIC regulators. It registers bucks and LDOs, accounts for hardware buck-merge modes, supports current limits and suspend operation, and exposes voltage-monitor enable/disable through regulator notification constraints.

## Important APIs and Data Structures

- `BFIELD()` builds `struct reg_field` definitions from register masks.
- `struct da9063_regulator_info` combines a regulator descriptor with mode, suspend, sleep, suspend voltage, over-current, and voltage-monitor bit metadata.
- `struct da9063_dev_model` maps PMIC type to the proper descriptor table length.
- `struct da9063_regulator` stores per-regulator runtime state and allocated regmap fields.
- `struct da9063_regulators_pdata` and `struct da9063_regulator_data` represent matched regulator init data from the `regulators` DT child.
- `da9063_buck_*_limits[]` tables define current-limit selector values for normal and merged buck groups.
- `da9063_buck_ops` and `da9063_ldo_ops` provide the regulator operation surfaces.
- `da9063_matches[]` maps DT child names such as `bcore1`, `bmem-bio-merged`, and `ldo11` to descriptor IDs.

## Control Flow

Probe parses regulator child nodes, selects the model based on the parent MFD `da9063->type`, reads `DA9063_REG_CONFIG_H`, and determines whether BCORE1/BCORE2 and BMEM/BIO are exposed separately or as merged regulators. It adjusts the regulator count accordingly, skips incompatible descriptor IDs while walking the table, allocates any required `regmap_field`s, validates voltage-monitor constraints if init data is present, and registers each regulator.

Buck mode control maps FAST, NORMAL, and STANDBY to DA9063 sync, auto, and sleep modes. LDO mode control uses sleep bits. Status reads combine the generic enable state with mode conversion. Suspend support writes alternate voltage selectors and suspend mode bits. Current-limit support uses descriptor current tables, and merged buck descriptors use expanded current-limit tables.

Voltage monitoring is handled by `da9063_set_xvp()`, which only supports enabling or disabling hardware monitoring and rejects nonzero limit values. `da9063_check_xvp_constraints()` requires under-voltage and over-voltage constraints to use at most one severity and to match each other, because one shared hardware monitor bit controls both sides.

The optional LDO limit IRQ path reads `DA9063_REG_STATUS_D` and sends over-current notifications for matching LDO descriptor bits.

## Dependencies

- DA9063 MFD parent data and register definitions from `linux/mfd/da9063/*`.
- Regmap, regmap fields, regulator core, machine constraints, and OF regulator parsing.
- A `regulators` child node for DT-based configuration.
- Platform IRQ named `LDO_LIM` for over-current notifications.

## Integration Points

- Registers as platform driver `DA9063_DRVNAME_REGULATORS` via `subsys_initcall()`.
- Integrates with the DA9063 MFD by using parent driver data and regmap.
- Exposes separate or merged buck regulators depending on OTP/config register state.
- Consumes DT regulator nodes and maps them to regulator init data and OF nodes.
- Sends regulator notifier events for LDO over-current.

## Risks

- Merge-mode logic is table-order sensitive; adding or reordering regulator IDs can register the wrong regulator set.
- Probe requires DT regulator definitions; missing or empty regulator nodes return `-ENODEV`.
- `da9063_set_xvp()` ignores severity except for validation, so users may assume finer-grained voltage-monitor behavior than hardware supports.
- The LDO IRQ is mandatory in this code path; `platform_get_irq_byname()` failure aborts probe.
- `da9063_buck_get_mode()` treats manual mode through the sleep bit fallback, which may obscure unexpected hardware state.

## Test and Build Signals

- Build with DA9063 MFD, regulator, regmap, OF regulator, and interrupt support.
- Test DA9063 and DA9063L model selection, including DT names absent from DA9063L.
- Validate both buck merge configurations by changing `DA9063_REG_CONFIG_H` and checking registered names/counts.
- Exercise regulator enable, voltage, current limit, mode, suspend, and voltage-monitor constraints.
- Simulate `LDO_LIM` status bits and confirm over-current notifier delivery.
