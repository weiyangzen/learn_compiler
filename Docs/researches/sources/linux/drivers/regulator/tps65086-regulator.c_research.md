# Research: sources/linux/drivers/regulator/tps65086-regulator.c

## Purpose
This file implements the regulator child driver for TPS65086 PMIC variants. It registers chip-specific sets of bucks, LDOs, VTT, and load switches, with optional 25 mV buck step mode and decay-mode configuration from device tree.

## Important APIs and Data Structures
- `struct tps65086_regulator` wraps a `regulator_desc` plus optional decay register and mask.
- `struct tps65086_regulator_config` selects one descriptor array and element count for a PMIC chip ID.
- Descriptor macros `TPS65086_REGULATOR()` and `TPS65086_SWITCH()` define voltage regulators and switch-only rails.
- `reg_ops` uses regmap helpers for voltage regulators; `switch_ops` exposes only enable, disable, and status.
- Linear range tables define default 10 mV buck ranges, 25 mV buck ranges, and LDOA ranges.

## Control Flow
`tps65086_regulator_probe()` gets the parent `struct tps65086`, switches on `chip_id` to select the proper descriptor array, stores it in the parent, prepares regulator config with parent regmap, and registers each descriptor.

During registration, `tps65086_of_parse_cb()` can replace buck linear ranges when `ti,regulator-step-size-25mv` is present. It can also write decay bits for BUCK1 through BUCK6 when `ti,regulator-decay` is present.

Runtime operations are almost entirely descriptor-driven through regmap helper callbacks.

## Dependencies
- Parent TPS65086 MFD provides chip ID, regmap, device pointer, and storage for `reg_config`.
- Regulator core and OF regulator parsing.
- Register constants and chip IDs come from `linux/mfd/tps65086.h`.

## Integration Points
- Platform driver name is `tps65086-regulator`.
- Regulator child nodes are under `regulators` and use names such as `buck1`, `ldoa1`, `vtt`, and `swa1`.
- Variant arrays distinguish TPS6508640, TPS65086401, TPS6508641, and TPS65086470 rail availability and enable bits.

## Risks
- OF parse callback mutates static descriptor arrays; this is safe for a single device instance but can leak per-board range changes across multiple instances.
- 25 mV mode is warned but ignored for non-buck regulators; invalid bindings may still probe.
- Decay-mode writes happen during parse/registration, so regmap errors abort regulator registration.
- Chip ID selection must match the parent MFD exactly or the wrong rail set is exposed.

## Test and Build Signals
- Build with TPS65086 MFD and regulator support.
- Probe tests should cover each chip ID and expected rail count.
- Device-tree tests should validate `ti,regulator-step-size-25mv` and `ti,regulator-decay` effects.
- Runtime tests should exercise representative buck voltage selection, LDO voltage selection, and switch enable status.
