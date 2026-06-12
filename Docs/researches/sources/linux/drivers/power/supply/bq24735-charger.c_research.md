# Research: sources/linux/drivers/power/supply/bq24735-charger.c

## Purpose

This file implements a charger driver for the TI bq24735 AC adapter/battery charger. It registers a mains-type power supply, configures charge current, charge voltage, and input current, exposes online and charging status, and supports enabling or disabling charging from the power-supply `STATUS` property.

The driver is intentionally smaller than the USB charger drivers in this group. It uses SMBus word operations and either an AC-detect GPIO, the chip AC-present bit, an IRQ, or a polling interval to track adapter presence.

## Important APIs/Data Structures

- `struct bq24735` stores the registered charger, power-supply descriptor, I2C client, platform data, mutex, optional status GPIO, delayed poll work, poll interval, and desired charging state.
- `struct bq24735_platform` comes from `linux/power/bq24735-charger.h` or parsed device tree data. It provides charge current, charge voltage, input current, external-control mode, supply name, and supplied-to metadata.
- `bq24735_write_word()`, `bq24735_read_word()`, and `bq24735_update_word()` are the SMBus word access helpers.
- `bq24735_config_charger()` writes configured charge current, charge voltage, and input current unless `ti,external-control` is active.
- `bq24735_enable_charging()` and `bq24735_disable_charging()` manipulate `BQ24735_CHARGE_OPT_CHG_DISABLE`, also respecting external-control mode.
- `bq24735_charger_properties` exposes `POWER_SUPPLY_PROP_STATUS` and `POWER_SUPPLY_PROP_ONLINE`; only `STATUS` is writeable.

## Control Flow

`bq24735_charger_probe()` allocates driver state, initializes `charging` to true, sources platform data either directly or through `bq24735_parse_dt_data()`, creates the power-supply name, sets up the descriptor/config, reads optional `ti,ac-detect` GPIO, and if AC is present, verifies manufacturer ID `0x0040` and device ID `0x000b` before enabling charging.

After hardware setup, the probe registers the mains power supply. If an IRQ exists, it requests a threaded handler on rising and falling edges. Otherwise, it optionally reads `poll-interval` and schedules delayed polling through `devm_delayed_work_autocancel()`.

Runtime status reads call `bq24735_charger_is_present()` and `bq24735_charger_is_charging()`. Setting `STATUS` updates the desired `charging` boolean, writes the hardware enable/disable bit unless external control is active, and sends `power_supply_changed()`.

The IRQ and polling paths both call `bq24735_update()`, which locks state, enables charging when the desired charging flag is true and AC is present, disables otherwise, unlocks, and notifies userspace.

## Dependencies

- I2C SMBus word-data operations.
- Power-supply framework.
- GPIO consumer API for optional AC-detect GPIO.
- IRQ framework for edge-triggered adapter events.
- Delayed work helper `devm_delayed_work_autocancel()` for polling fallback.
- OF parsing for `ti,charge-current`, `ti,charge-voltage`, `ti,input-current`, and `ti,external-control`.
- Platform header `linux/power/bq24735-charger.h`.

## Integration Points

- The driver binds as I2C device `bq24735-charger` and OF compatible `ti,bq24735`.
- Device tree may provide charge/input limits, external-control mode, AC-detect GPIO, and `poll-interval`.
- The power-supply type is `POWER_SUPPLY_TYPE_MAINS`; the supply name comes from platform data or defaults to `bq24735@<dev_name>`.
- `supplied_to` and `num_supplicants` are forwarded from platform data into `power_supply_config`.
- External-control mode makes the Linux driver report/control state without programming charge current, voltage, input current, or enable bits.

## Risks

- Manufacturer/device ID checks only run when the charger is present. An absent adapter can let probe succeed without validating chip identity.
- `STATUS` is used as a write control for charging enablement, which is a coarse interface and accepts only charging/not-charging/discharging values.
- In external-control mode, enable/disable/config functions no-op, so userspace writes can appear accepted while hardware is controlled elsewhere.
- Polling is optional and silently disabled when no IRQ and no nonzero `poll-interval` are provided.
- Charge current, voltage, and input current values are masked directly before writing; the caller must provide hardware-encoded compatible values.

## Test/Build Signals

- Build coverage should include I2C, power-supply, GPIO, OF, IRQ, and devm helper support.
- Probe tests should cover platform data absence, DT parsing, AC-present and AC-absent cases, ID mismatch, GPIO errors, IRQ registration, and polling fallback.
- Functional tests should verify `ONLINE`, `STATUS`, status writes, external-control no-op behavior, and adapter edge/poll notifications.
- Hardware tests should confirm correct SMBus word endianness and masking for charge current, charge voltage, input current, and charge-disable bit.
