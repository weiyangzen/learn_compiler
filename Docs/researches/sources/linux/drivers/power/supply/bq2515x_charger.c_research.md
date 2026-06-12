# Research: sources/linux/drivers/power/supply/bq2515x_charger.c

## Purpose

This file implements the TI bq25150 and bq25155 charger driver. It registers separate mains and battery power supplies, initializes the charger through regmap, supports GPIO-controlled wake/reset/powerdown/charge-enable lines, exposes charger limits as writable power-supply properties, and reports battery voltage/current through the chip ADC registers.

## Important APIs/Data Structures

- `struct bq2515x_device` is the core state object. It stores mains and battery power supplies, regmap, device pointer, optional reset/powerdown/ac-detect/charge-enable GPIOs, chip info, model name, cached mains-online state, and initialization data.
- `struct bq2515x_info` selects a regmap config and default input current limit for bq25150 versus bq25155.
- `struct bq2515x_init_data` stores input current limit, fast charge current, battery regulation voltage, and precharge current.
- `bq25150_reg_defaults[]` and `bq25155_reg_defaults[]` seed regmap cache defaults for the two variants.
- `bq2515x_wake_up()` uses powerdown and reset GPIOs to exit ship mode, then enables VBAT and ICHG ADC reads.
- Current/voltage conversion helpers include `bq2515x_get_battery_voltage_now()`, `bq2515x_get_battery_current_now()`, `bq2515x_get_const_charge_current()`, `bq2515x_set_const_charge_current()`, `bq2515x_get_precharge_current()`, `bq2515x_set_precharge_current()`, `bq2515x_get_batt_reg()`, `bq2515x_set_batt_reg()`, `bq2515x_get_ilim_lvl()`, and `bq2515x_set_ilim_lvl()`.
- `bq2515x_mains_desc` exposes online, status, health, input current limit, model/manufacturer, constant charge voltage/current, and precharge current.
- `bq2515x_battery_desc` exposes voltage now, current now, and maximum charge current/voltage values.

## Control Flow

`bq2515x_probe()` allocates the device state, copies the model name from the I2C ID, gets chip match data, initializes I2C regmap, stores client data, builds the power-supply config, reads firmware properties and optional GPIOs through `bq2515x_read_properties()`, registers mains and battery power supplies, then calls `bq2515x_hw_init()`.

`bq2515x_hw_init()` disables watchdog and hardware reset timers, applies input current limit, reads battery info from the mains power supply, falls back to defaults when battery info is absent, and programs charge current, battery regulation voltage, and precharge current.

Property reads update or use `mains_online`. Mains properties report or set charger limits and derive status/health from STAT/FLAG registers. Battery properties expose ADC voltage/current readings and configured maximum charge limits. If mains is offline, voltage reads may wake the device from ship mode, while current reads return `-ENODATA`.

There is no IRQ handler in this driver. Online state is refreshed synchronously when queried, using the AC-detect GPIO if present or STAT0 `VIN_GOOD` otherwise.

## Dependencies

- I2C and regmap with `REGCACHE_MAPLE`.
- Power-supply framework and battery-info parsing.
- GPIO consumer API for `ac-detect`, `reset`, `powerdown`, and `charge-enable`.
- Device property API for `input-current-limit-microamp`.
- The driver relies on regmap volatile-register classification for status/flag and ADC registers.

## Integration Points

- I2C IDs and OF compatibles bind `bq25150` and `bq25155`.
- The power supplies are named `bq2515x-mains` and `bq2515x-battery`.
- Firmware can provide `input-current-limit-microamp`; absent values fall back to variant defaults.
- Battery information supplies `constant_charge_current_max_ua`, `constant_charge_voltage_max_uv`, and `precharge_current_ua`; absence uses driver defaults.
- Optional GPIO names are `ac-detect`, `reset`, `powerdown`, and `charge-enable`.

## Risks

- The driver assumes GPIO pointers are usable in several helpers. Optional GPIO absence, especially for reset/powerdown/charge-enable, needs hardware-specific validation.
- `bq2515x_update_ps_status()` returns whether status changed, but `bq2515x_battery_get_property()` treats any nonzero value as an error. That can cause a property read to fail on an online-state transition.
- `bq2515x_wake_up()` first returns immediately if `regmap_read(STAT0)` fails, even though the comment says a failed read should trigger wakeup; this deserves review against actual hardware behavior.
- Charge current and precharge current share the charge-current range bit, so changing one setting can affect interpretation of the other.
- There is no IRQ or polling notification path; userspace may only learn online/status changes after property reads unless another layer polls.
- ADC conversions and status logic use integer math and bit tests that should be checked against datasheet units.

## Test/Build Signals

- Build coverage should include I2C, regmap, power-supply, GPIO, and OF.
- Probe tests should cover both variants, missing battery info defaulting, GPIO probe failures, and input-current-limit property parsing.
- Functional tests should cover mains property reads/writes, battery voltage/current ADC reads, offline current `-ENODATA`, ship-mode wake behavior, charger disable through CE/register, and health mapping for thermal, OVP, and safety-timer faults.
- Regression tests should specifically exercise online-state transitions during `bq2515x_battery_get_property()` because of the nonzero return handling in `bq2515x_update_ps_status()`.
