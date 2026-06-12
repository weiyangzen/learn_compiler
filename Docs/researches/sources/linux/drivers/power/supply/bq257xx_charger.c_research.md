# Research: sources/linux/drivers/power/supply/bq257xx_charger.c

## Purpose

This file implements the charger subdriver for the TI bq257xx MFD family, currently with bq25703-specific operations. It is a platform driver rather than a direct I2C driver: it receives the parent `struct bq257xx_device`, uses the parent regmap, registers a USB charger power supply, programs charge/input/system-voltage limits, reports ADC-derived battery current/voltage, and reacts to supplier/IRQ changes including USB PD current limits.

## Important APIs/Data Structures

- `struct bq257xx_chg` stores chip operations, parent MFD device, registered charger, cached online/charge/fault state, supplier USB type and supplied state, and maximum input current, charge voltage, charge current, and minimum system voltage.
- `struct bq257xx_chip_info` contains hardware callbacks for init, shutdown, state read, charge-current set, charge-voltage set, and input-current set.
- `bq25703_get_state()` reads `BQ25703_CHARGER_STATUS` and updates online, fast-charge, pre-charge, AC over-voltage, battery over-current, and AC over-current flags.
- bq25703 helpers get/set minimum system voltage, charge current, charge voltage, input current, ADC battery current, and ADC battery voltage using `FIELD_GET()`/`FIELD_PREP()` and constants from `linux/mfd/bq257xx.h`.
- `bq257xx_power_supply_desc` exposes manufacturer, status, online, health, input current limit, current now, voltage now, max charge voltage/current, minimum voltage, and USB type. Input current limit and max charge current/voltage are writeable.

## Control Flow

`bq257xx_charger_probe()` inherits the OF node from the parent, obtains the parent `bq257xx_device` from the parent drvdata, allocates charger state, selects `bq25703_chip_info`, registers the power supply, parses battery and firmware configuration through `bq257xx_parse_dt()`, initializes hardware, and optionally requests the parent I2C IRQ as a threaded rising/falling edge interrupt.

`bq257xx_parse_dt()` reads battery info from the just-registered charger. It requires valid `voltage_min_design_uv`, `constant_charge_voltage_max_uv`, and `constant_charge_current_max_ua`, then reads optional `input-current-limit-microamp` or falls back to the bq25703 default.

`bq25703_hw_init()` disables the watchdog, programs max charge current, max charge voltage, minimum system voltage, and max input current, disables low-power mode, enables and starts ADC conversion, sets full-scale ADC mode, and enables all ADC channels used by the driver.

Property reads first refresh hardware state, then map state to power-supply status and health or read live register values. `bq257xx_external_power_changed()` checks whether the charger is supplied, reads supplier USB type, uses supplier `CURRENT_MAX` for USB PD/PD_DRP/PD_PPS when available, reapplies charge current, input current, and voltage limits after input changes, and notifies userspace. The IRQ handler simply invokes this external-power-change path.

Shutdown calls the chip shutdown callback, which enables low-power mode.

## Dependencies

- Parent MFD driver and header `linux/mfd/bq257xx.h` for register definitions, constants, regmap, and I2C client.
- Platform driver framework.
- Power-supply framework, including battery-info parsing, supplier checks, and supplier property reads.
- Regmap and bitfield helpers.
- IRQ framework using the parent I2C IRQ.
- Device property API for input current limit.

## Integration Points

- The platform driver name is `bq257xx-charger`; it expects a parent MFD device with drvdata containing `struct bq257xx_device`.
- The power supply is named `bq257xx-charger` and advertises USB Type-C, PD, PD_DRP, PD_PPS, and unknown types.
- Required battery info comes from the battery node associated with the power supply: minimum design voltage, max constant charge voltage, and max constant charge current.
- Optional firmware property `input-current-limit-microamp` sets the default input current ceiling.
- Supplier power supplies influence `USB_TYPE` and, for USB PD-like suppliers, dynamic input current through `POWER_SUPPLY_PROP_CURRENT_MAX`.

## Risks

- Probe registers the power supply before parsing battery info because parsing uses `power_supply_get_battery_info()`. Failure after registration is devm-cleaned, but the order is important.
- Only bq25703 operations are currently wired into the chip-info table; additional bq257xx variants require new callbacks and limits.
- `bq257xx_external_power_changed()` returns early on supplier property failures without notifying userspace, so transient supplier errors can leave stale USB type/current state.
- The driver reapplies max charge current after supply insertion because hardware clears the register on removal; missing this path would prevent charging.
- ADC setup is always enabled during init, which has power implications and depends on parent regmap access being ready.
- The minimum system voltage setter clamps to `pdata->vsys_min` as the upper bound, so invalid battery info can restrict user-visible `VOLTAGE_MIN` behavior.

## Test/Build Signals

- Build coverage should include the bq257xx MFD header/parent, platform driver support, regmap, power-supply, property APIs, and IRQ support.
- Probe tests should cover missing parent drvdata, missing/invalid battery info, default versus configured input current limit, hardware-init register writes, and optional IRQ request.
- Functional tests should verify status, online, health, USB type, input current, battery current/voltage ADC readings, charge current/voltage max, and minimum system voltage.
- Supplier-change tests should cover no supplier, non-PD supplier, PD supplier with `CURRENT_MAX`, input removal clearing/reapplying charge settings, and IRQ-driven external-power updates.
- Shutdown tests should verify low-power mode is enabled.
