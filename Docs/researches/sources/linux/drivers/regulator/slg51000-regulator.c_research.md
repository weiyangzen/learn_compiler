# Research: sources/linux/drivers/regulator/slg51000-regulator.c

## Purpose
This file implements the I2C regulator driver for Dialog/Renesas SLG51000 multi-output high-PSRR regulators. It registers seven LDOs, dynamically adjusts each descriptor from chip MIN/MAX/range registers, supports optional GPIO enable per LDO, handles bypass-mode LDOs as switches, and reports interrupt events.

## Important APIs and Data Structures
`struct slg51000` stores the device, regmap, per-LDO descriptors and regulator devices, optional chip-select GPIO, and IRQ. `struct slg51000_evt_sta` maps event registers to status registers for each LDO and system-control events. Regmap access tables restrict readable, writeable, and volatile register regions. `slg51000_regl_ops` exposes voltage regulator operations, while `slg51000_switch_ops` exposes enable-only behavior when LDO5 or LDO6 is configured as a bypass switch.

## Control Flow
`slg51000_i2c_probe()` optionally asserts the `dlg,cs` GPIO, waits for startup, initializes a 16-bit-register regmap, calls `slg51000_regulator_init()`, logs fault history, and requests a threaded IRQ if one is configured. Regulator init reads each LDO's MIN/MAX selector registers, adjusts `linear_min_sel`, `n_voltages`, and `min_uV`, handles LDO1/LDO2 low/high voltage range selection, switches LDO5/LDO6 to switch ops if bypass mode is set, and registers the descriptor. The IRQ handler bulk-reads event/status/mask triplets, reports OTP CRC messages, sends over-current notifications per LDO, and sends over-temperature notifications when system high-temperature events are unmasked.

## Dependencies
The driver depends on I2C, regmap, GPIO descriptors, threaded IRQ support, OF regulator parsing, and the regulator framework. It includes the companion local header `slg51000-regulator.h` for all register addresses and bit definitions.

## Integration Points
Device-tree integration uses an I2C device named `slg51000`, optional `dlg,cs` chip-select GPIO, optional per-regulator `enable` GPIOs, and child regulator nodes under `regulators` named `ldo1` through `ldo7`. Regulator notifications integrate over-current and over-temperature events with consumers and system policy.

## Risks
The global `regls_desc` descriptors are modified at runtime based on hardware registers, which can be risky for multiple instances. The IRQ handler assumes event, status, and mask registers are contiguous for bulk reads. `slg51000_clear_fault_log()` logs faults but does not clear them despite its name. Optional per-LDO enable GPIO acquisition ignores all errors, which can hide malformed GPIO descriptions.

## Test and Build Signals
Build should compile with the local SLG51000 header, I2C, regmap, GPIO, IRQ, and regulator support. Runtime validation should cover descriptor adjustment from MIN/MAX registers, LDO1/LDO2 voltage range selection, LDO5/LDO6 bypass switch mode, per-regulator enable GPIOs, chip-select GPIO startup, IRQ handling for over-current and thermal warnings, and behavior with no IRQ configured.
