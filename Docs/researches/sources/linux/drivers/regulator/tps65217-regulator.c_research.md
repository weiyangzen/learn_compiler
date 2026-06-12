# Research: sources/linux/drivers/regulator/tps65217-regulator.c

## Purpose
This file implements the regulator child driver for the TI TPS65217 PMIC. It registers three DCDC regulators and four LDO regulators, using TPS65217 password-protected writes for enable, voltage, and suspend sequencing.

## Important APIs and Data Structures
- `TPS65217_REGULATOR()` builds descriptors with voltage table or linear range data, enable masks, vsel registers, and sequence/bypass fields.
- `tps65217_pmic_ops` handles DCDCs and LDO2-LDO4 through linear ranges.
- `tps65217_pmic_ldo1_ops` handles LDO1 through a fixed voltage table.
- The parent `struct tps65217` supplies regmap, protected read/write helpers, and `strobes` storage.

## Control Flow
Probe gets the parent MFD state and optional board data, allocates the `strobes` array, and registers all TPS65217 regulators with parent regmap and init data. After each registration it reads the regulator sequence register and stores the current bypass/strobe bits for future suspend-disable restoration.

Enable and disable validate the regulator ID and update `TPS65217_REG_ENABLE` using protection level 1. Voltage selection writes the regulator's vsel field with protection level 2 and sets the GO bit in `DEFSLEW` for DCDC1-DCDC3. Suspend enable clears the bypass/strobe bits, while suspend disable restores the stored strobe value.

## Dependencies
- Parent TPS65217 MFD, including protected `set_bits`, `clear_bits`, and register read helpers.
- Regulator framework and OF regulator support.
- Register constants and regulator IDs from `linux/mfd/tps65217.h`.

## Integration Points
- Platform driver name and alias are `tps65217-pmic`.
- Regulator child names are `dcdc1`, `dcdc2`, `dcdc3`, `ldo1`, `ldo2`, `ldo3`, and `ldo4` under `regulators`.
- Board data may provide per-regulator init constraints.

## Risks
- Protected writes require the correct protection level; changing helpers to generic regmap writes would break hardware updates.
- Suspend-disable fails if the original strobe value was zero, except no special fallback exists in this driver.
- DCDC voltage changes rely on the GO bit after vsel programming; missing that write would leave voltage transitions unapplied.
- LDO3/LDO4 enable masks combine LS enable bits with local voltage-register enable bits, so descriptor masks must remain exact.

## Test and Build Signals
- Build with TPS65217 MFD and regulator support.
- Probe should register seven regulators and read all sequence registers successfully.
- Runtime tests should change DCDC voltages and verify GO-bit writes.
- Suspend tests should validate sequence/strobe clear and restore behavior for each rail.
