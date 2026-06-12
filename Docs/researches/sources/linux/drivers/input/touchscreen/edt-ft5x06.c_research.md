# Research: sources/linux/drivers/input/touchscreen/edt-ft5x06.c

## Purpose

This file implements an I2C driver for EDT/FocalTech FT5x06-family touchscreens and related variants. It identifies controller family/version, configures register maps and tunables, reports multitouch events, exposes sysfs settings, optionally exposes M06 factory/debugfs raw data, and handles power/reset suspend modes.

## Important APIs/Data Structures

- `struct edt_ft5x06_ts_data` is the main state object, holding client/input/regmap, GPIOs, regulators, version/model data, register addresses, tunable parameters, touch-data layout, debug buffers, and synchronization.
- `struct edt_reg_addr` maps logical settings to version-specific register addresses.
- `struct edt_ft5x06_attribute` backs sysfs tunables such as `gain`, `offset`, `threshold`, and `report_rate`.
- `edt_ft5x06_ts_isr()` reads touch data through regmap and reports MT slots.
- `edt_ft5x06_ts_identify()` detects M06, M09, M12, EV, or generic FT variants and may replace the regmap with an M06 custom regmap.
- Debugfs helpers switch M06 devices between work and factory mode and read raw sensor data.

## Control Flow

Probe allocates state, initializes an initial I2C regmap, records a cleanup action because regmap may be replaced, resolves chip data for supported point count, enables `iovcc` then `vcc`, obtains reset and wake GPIOs, chooses a suspend mode, wakes/resets the controller, allocates input, identifies the controller, performs a dummy read, sets touch-data layout and register address maps, applies firmware properties and current register parameters, optionally sets report rate, configures input ranges and MT slots, requests the IRQ, registers input, and prepares debugfs. IRQ handling bulk-reads the current touch report, iterates all supported point records, ignores reserved events and M06 bogus down events, extracts X/Y/id, swaps axes for EV_FT, reports active slots, pointer emulation, and sync. Sysfs reads/writes guard against factory mode, use version-specific registers, and keep cached values synchronized. Suspend enters hibernate or powers off depending on available GPIOs; resume restores regulators/reset and register parameters or toggles wake GPIO.

## Dependencies

- I2C, regmap, regulators `vcc`/`iovcc`, optional `reset` and `wake` GPIOs.
- Input MT and touchscreen-property helpers.
- Sysfs attribute groups via `edt_ft5x06_groups`.
- Optional debugfs for M06 factory/raw-data support.
- OF and I2C IDs for EDT, Evervision, and FocalTech variants.

## Integration Points

- Device properties can set thresholds, gain/offset values, and `report-rate-hz`.
- Debugfs entries live under the I2C client's debugfs directory: `num_x`, `num_y`, `mode`, and `raw_data`.
- Sysfs exposes model, firmware version, error counters, and tuning controls.
- Power sequencing assumes IOVCC precedes VCC and reset timing matches the controller datasheet.

## Risks

- Family identification is partly heuristic for generic FocalTech firmware.
- M06 uses a custom regmap with CRC/header validation; wrong mode selection or factory-mode transitions can break normal IRQ reporting.
- Sysfs settings are blocked in factory mode, so userspace sequencing matters.
- Power-off suspend disables IRQ due to undefined line state; incorrect suspend-mode detection can leave interrupts or supplies inconsistent.
- Touch report parsing assumes per-version fixed layouts and max point counts from match data.

## Test/Build Signals

- Build signal: `module_i2c_driver(edt_ft5x06_ts_driver)` registers with sysfs groups and PM ops.
- Probe signal: model/firmware identification and register parameter reads should complete before IRQ request.
- Runtime signal: IRQs should produce direct MT events with stable slot IDs and pointer emulation.
- Sysfs/debug signal: tunable attributes should reflect register values; M06 debugfs raw data should work only after entering factory mode.
- PM signal: hibernate, wake-GPIO resume, and power-off/reset resume paths should restore reporting.
