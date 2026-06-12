# Research: sources/linux/drivers/regulator/tps65218-regulator.c

## Purpose
This file implements the regulator child driver for the TI TPS65218 PMIC. It registers DCDC regulators, LDO1, and current-limited load switches LS2/LS3 with protected register writes and suspend sequencing.

## Important APIs and Data Structures
- `TPS65218_REGULATOR()` builds descriptors for voltage and current regulators, including voltage ranges, current-limit tables, enable bits, fixed voltages, ramp delays, and bypass/strobe fields.
- `tps65218_dcdc12_ops`, `tps65218_ldo1_dcdc34_ops`, `tps65218_dcdc56_pmic_ops`, and `tps65218_ls23_ops` define behavior by rail class.
- `ls3_currents` is the shared current-limit table for LS2 and LS3.
- Parent `struct tps65218` provides regmap, revision, protected write helpers, and `strobes`.

## Control Flow
Probe prepares regulator config using the parent OF node and regmap, allocates `strobes`, registers each descriptor, then reads each descriptor's bypass register to save existing sequence bits.

Voltage selector writes use `tps65218_set_bits()` with protection level 1. DCDC1 and DCDC2 additionally set the slew GO bit. Enable and disable use protected writes to each rail's enable register. Suspend disable restores saved strobe bits, with special handling for DCDC3: revision 2.1 refuses to disable it in suspend, and zero strobe values are defaulted to `3` for DCDC3.

LS2/LS3 current limit operations select an exact input-current value or the highest current within a min/max range and write the current selector field.

## Dependencies
- Parent TPS65218 MFD and protected register helpers.
- Regulator core and OF regulator matching.
- Regmap for strobe reads and generic status helpers.

## Integration Points
- Platform driver name is `tps65218-pmic`, with platform ID `tps65218-regulator`.
- Regulator OF names use `regulator-dcdc1` through `regulator-ldo1`, plus `regulator-ls2` and `regulator-ls3`.
- DCDC5 and DCDC6 are fixed-voltage regulators with enable/suspend control only.

## Risks
- The probe loop reads `bypass_reg` even for LS2/LS3 descriptors that use zero bypass fields, so behavior depends on register 0 reads being valid for these entries.
- Current-limit setting uses exact table values for input-current requests, which may reject nearby valid ranges.
- DCDC3 suspend behavior is revision-specific and can cause reboot issues if changed.
- Protected write levels and GO-bit sequencing are hardware-sensitive.

## Test and Build Signals
- Build with TPS65218 MFD, regmap, OF, and regulator support.
- Probe tests should verify all voltage and current regulators register.
- Runtime tests should change DCDC1/DCDC2 voltage and observe GO-bit behavior.
- Current-limit tests should exercise valid LS2/LS3 entries and invalid values.
