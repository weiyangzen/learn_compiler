# Research: sources/linux/drivers/regulator/tps65219-regulator.c

## Purpose
This file implements the regulator child driver for TPS65214, TPS65215, and TPS65219 PMICs. It registers common buck regulators plus chip-specific LDOs, supports standby-mode configuration and LDO bypass, and wires PMIC IRQs to regulator notifier events.

## Important APIs and Data Structures
- `struct tps65219_regulator_irq_type` maps platform IRQ names to regulator names, human-readable events, and regulator notifier events.
- `struct tps65219_regulator_irq_data` stores the device, IRQ type, and regulator device pointer slot for callbacks.
- `TPS65219_REGULATOR()` builds descriptors with voltage ranges, enable masks, current fields, ramp delays, fixed voltages, and bypass masks.
- `struct tps65219_chip_data` selects common descriptors, chip-specific descriptors, and common/chip-specific IRQ maps.
- Regulator ops are split into `bucks_ops`, `ldos_1_2_ops`, and `ldos_3_4_ops`.

## Control Flow
Probe identifies the chip from the platform ID, selects `chip_info_table`, registers common buck descriptors, then registers the chip-specific LDO descriptors. It then requests every common IRQ and every chip-specific IRQ by name, allocating small IRQ data records and binding them to `tps65219_regulator_irq_handler()`.

Mode setting writes the rail's enable mask into `STBY_1_CONFIG` for normal mode and clears it for standby mode. Mode read checks the bit corresponding to the regulator ID. Voltage and enable operations are descriptor-driven through regmap helpers. LDO1/LDO2 on applicable chips support bypass via generic bypass helpers.

## Dependencies
- Parent TPS65219 MFD for regmap, device pointer, and PMIC ID platform devices.
- Platform IRQ resources named exactly as the tables require.
- Regulator core, OF regulator support, and notifier infrastructure.

## Integration Points
- Platform IDs are `tps65214-regulator`, `tps65215-regulator`, and `tps65219-regulator`.
- Common buck names are `buck1`, `buck2`, and `buck3`; LDO availability and names vary by chip.
- Regulator notifiers report short circuit, overcurrent, undervoltage, residual voltage, temperature, and transition-timeout events.

## Risks
- IRQ data records do not assign `rdev`, so notifier calls with a NULL regulator device would not notify a specific rail; this is a significant integration point to verify.
- Probe fails if any listed IRQ name is missing, so platform IRQ resources must be complete for the selected chip.
- `tps65219_get_mode()` returns a negative regmap error through an unsigned return type.
- Standby-mode bit interpretation must match hardware semantics; set means normal in `set_mode()` but `get_mode()` currently returns standby when the bit is set.

## Test and Build Signals
- Build with TPS65219 MFD, regmap, IRQ, OF, and regulator support.
- Probe tests should cover all three platform IDs and complete IRQ-resource tables.
- Runtime tests should exercise buck voltage changes, LDO bypass, and standby/normal mode transitions.
- Fault-injection tests should trigger IRQ handlers and confirm expected regulator notifier behavior.
