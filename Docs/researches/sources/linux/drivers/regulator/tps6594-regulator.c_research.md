# Research: sources/linux/drivers/regulator/tps6594-regulator.c

## Purpose
This file implements regulator support for TI TPS6594-family PMICs and close variants such as TPS65224, TPS652G1, and LP8764. It registers buck, LDO, and multi-phase buck regulator descriptors and wires PMIC fault IRQs into regulator notifier events.

## Important APIs and Data Structures
- `TPS6594_REGULATOR()` builds `struct regulator_desc` entries with regmap-backed voltage, enable, bypass, and optional current-limit fields.
- `tps6594_buck_regs`, `tps65224_buck_regs`, `tps6594_ldo_regs`, `tps65224_ldo_regs`, and multi-phase arrays describe the supported rails per chip family.
- `struct tps6594_regulator_desc` groups descriptor tables and IRQ metadata for each compatible variant.
- `struct tps6594_regulator_irq_type` maps named platform IRQs to regulator names, fault labels, and `REGULATOR_EVENT_*` values.
- `tps6594_bucks_ops`, `tps6594_ldos_1_2_3_ops`, and `tps6594_ldos_4_ops` are thin regulator-core regmap operation sets.

## Control Flow
Probe selects a chip-family descriptor from the parent MFD state, prepares a `regulator_config` with the parent regmap, and discovers the regulators child node. It reads multi-phase buck configuration from PMIC device tree properties, registers any matching multi-phase rail first, and then registers individual buck and LDO descriptors that are not consumed by a multi-phase grouping.

For each registered regulator, the driver requests the corresponding named fault IRQs. The threaded IRQ handler logs the fault and calls `regulator_notifier_call_chain()` with the event from the IRQ table. External monitor IRQs use a separate data structure because they are not tied to a specific `regulator_dev`.

## Dependencies
- Parent `struct tps6594` MFD device, including `dev`, `regmap`, chip ID, and IRQ names from `linux/mfd/tps6594.h`.
- Regulator core regmap helpers for enable, voltage selector, bypass, ramp delay, and notifier behavior.
- Device tree regulator child nodes under `regulators`, including optional multi-phase buck nodes.
- Platform IRQ resources with names matching the PMIC MFD IRQ definitions.

## Integration Points
- The driver binds as a platform child of the TPS6594 MFD and uses the parent regmap rather than owning bus access.
- Regulator OF names such as `buck1`, `buck12`, `buck1234`, and `ldo1` define consumer-visible supplies.
- Fault events integrate with consumers through the regulator notifier chain.
- Variant descriptor tables are the boundary between common regulator registration code and chip-specific rail/IRQ coverage.

## Risks
- Multi-phase buck registration must suppress duplicate single-buck registration; a mismatch between DT grouping and descriptor IDs can expose overlapping controls.
- IRQ request failure currently aborts probe for missing named IRQs on paths that expect fault handling.
- TPS6594 and TPS65224 use different voltage masks and ranges behind similar rail names, so variant selection errors can produce invalid voltage programming.
- External monitor IRQs are not associated with an `rdev`, so their user-visible reporting is limited to logging.

## Test and Build Signals
- Build requires the TPS6594 MFD headers, regmap, OF regulator support, and regulator framework.
- Probe tests should cover TPS6594, TPS65224, TPS652G1, and LP8764 descriptor selection.
- Device tree tests should verify single buck, supported multi-phase buck combinations, and LDO bypass support.
- Runtime tests should inject or trigger named fault IRQs and confirm the expected regulator notifier events.
