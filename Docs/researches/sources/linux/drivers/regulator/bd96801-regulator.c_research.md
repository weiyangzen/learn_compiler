# Research: sources/linux/drivers/regulator/bd96801-regulator.c

## Purpose
This file implements basic regulator support for the ROHM BD96801 scalable PMIC family, including BD96801, BD96802, BD96805, and BD96806. It supports buck and LDO registration, runtime buck voltage tuning, LDO mode detection, standby keep-on configuration, and regulator fault notification wiring.

The source explicitly limits scope: STBY-state configuration of safety limits is not implemented because reliable use requires coordination with system-specific PMIC state transitions.

## Important APIs and Data Structures
- `struct bd96801_irqinfo` templates describe individual INTB fault IRQs, protection type, error/warning configuration, IRQ name, and regulator IRQ descriptor.
- `struct bd96801_regulator_data` stores each regulator descriptor, initial-voltage ranges, IRQ descriptors, cached initial voltage, LDO mode register, and aggregated LDO error flags.
- `struct bd96801_pmic_data` stores the per-chip regulator table, parent regmap, fatal indicator, and regulator count.
- Chip templates `bd96801_data`, `bd96802_data`, `bd96805_data`, and `bd96806_data` define which regulators exist and which voltage/tuning ranges they use.
- Regulator ops are split between buck tuning (`bd96801_buck_ops`), normal LDO linear ranges (`bd96801_ldo_ops`), and LDO table mode (`bd96801_ldo_table_ops`).

## Control Flow
Buck voltages are modeled as an initial hardware voltage plus a runtime tuning offset. `buck_get_initial_voltage()` reads the initial VOUT selector from `BD96801_INT_VOUT_BASE_REG + id`, maps it through the chip-specific initial range, and caches the result. `bd96801_list_voltage_lr()` then adds that cached initial voltage to the selected tuning range value.

LDO voltage behavior depends on hardware mode. `get_ldo_initial_voltage()` reads the LDO voltage-level register. In DDR or SD mode it replaces the descriptor voltage table, operations, mask, and selector register so the regulator core sees the two-value mode-specific table. Otherwise it leaves the normal linear-range descriptor in place.

`bd96801_walk_regulator_dt()` walks the parent `regulators` node, initializes voltage modeling for matching children, and writes `BD96801_ALWAYS_ON_REG` bits for regulators marked `rohm,keep-on-stby`.

`bd96801_probe()` duplicates the chip template with `devm_kmemdup()`, allocates per-instance IRQ info copies, obtains the parent regmap, checks whether an `errb` interrupt name exists, walks regulator DT, registers each regulator, installs INTB handlers for each configured protection IRQ, optionally installs per-regulator and global ERRB handlers, and registers a shared core thermal handler for LDOs that requested thermal notifications.

## Dependencies
- Parent MFD regmap and platform IDs with template pointers.
- ROHM BD96801 register definitions from `linux/mfd/rohm-bd96801.h`.
- Regulator core support for regmap status, ramp delays, IRQ helpers, notifier error mapping, and OF regulator descriptors.
- Linear-range helpers for voltage mapping.
- Device tree regulator children under `regulators`, optional `rohm,keep-on-stby`, and named interrupts for INTB/ERRB events such as per-regulator over-current, over-voltage, under-voltage, global ERRB names, and `core-thermal`.

## Integration Points
- Platform IDs are `bd96801-regulator`, `bd96802-regulator`, `bd96805-regulator`, and `bd96806-regulator`; driver name is `bd96801-pmic`.
- BD96801/BD96805 register seven regulators: four bucks and three LDOs. BD96802/BD96806 register two bucks.
- The regulator framework sees inverted enable bits through descriptor `enable_is_inverted`.
- INTB and ERRB hardware fault lines are translated into regulator notifications by `devm_regulator_irq_helper()`.

## Risks
- The `devm_kmemdup()` size uses `sizeof(bd96801_data)` regardless of selected template. The current struct type is fixed-size, but this should be treated carefully if templates or struct layout change.
- Buck voltage reporting depends on probe-time cached initial voltage. The file documents that changing the initial voltage requires disabled/STBY handling not implemented here.
- Missing optional IRQs are often skipped, but configured protection IRQ lookup failures in `bd96801_rdev_intb_irqs()` return errors. DT interrupt naming needs to match the template exactly.
- LDO mode changes mutate descriptors before registration; incorrect mode reads or unexpected hardware states expose the wrong voltage model.

## Test and Build Signals
- Build should cover BD96801 MFD headers, regulator IRQ helper APIs, and linear-range helpers.
- Probe tests should cover all four platform IDs and verify correct regulator counts.
- DT tests should include `rohm,keep-on-stby`, normal LDO mode, SD/DDR LDO modes, presence/absence of `errb`, and representative named INTB IRQs.
- Runtime tests should verify buck voltage listing includes cached initial voltage, ramp-delay setting works for bucks, and IRQ helpers emit expected fail/protection notifications.
