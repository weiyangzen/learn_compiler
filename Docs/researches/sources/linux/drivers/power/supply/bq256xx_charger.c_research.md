# Research: sources/linux/drivers/power/supply/bq256xx_charger.c

## Purpose

This file implements the TI bq256xx charger driver for bq25600, bq25600d, bq25601, bq25601d, bq25611d, bq25618, and bq25619 variants. It registers a USB charger power supply plus a battery power supply, exposes charger status/health/USB type and writable current/voltage limits, handles chip-specific register encodings through callback tables, watches charger IRQs, and optionally reports USB PHY notifier events.

## Important APIs/Data Structures

- `struct bq256xx_device` stores the I2C client, device, charger and battery power supplies, mutex, regmap, optional USB2/USB3 PHYs, notifier/work item, model name, initialization data, chip-info table entry, cached state, and watchdog timeout.
- `struct bq256xx_init_data` contains charge current, input current limit, regulation voltage, termination/precharge current, input voltage limit, max current/voltage limits, and thermistor-ignore flag.
- `struct bq256xx_state` captures VBUS status, charge status, power-good online state, watchdog fault, battery fault, charge fault, and NTC fault.
- `struct bq256xx_chip_info` is the variant dispatch table. It selects regmap defaults, get/set callbacks for charge current, input current, battery regulation voltage, termination current, precharge current, input voltage limit, charge type, optional TS ignore, default/max limits, and whether BC1.2 USB detection is present.
- Register default tables differ for bq2560x, bq25611d, and bq25618/bq25619 families.
- `bq256xx_power_supply_desc` exposes the charger properties. `bq256xx_battery_desc` exposes max charge current and voltage.
- `bq256xx_charger_reset()` resets hardware and unregisters USB notifiers via `devm_add_action_or_reset()`.

## Control Flow

`bq256xx_probe()` allocates state, resolves chip match data, initializes the mutex and model name, creates the regmap using the variant config, parses firmware settings with `bq256xx_parse_dt()`, registers reset cleanup, optionally registers USB2/USB3 PHY notifiers, registers charger and battery power supplies, requests a falling-edge threaded IRQ if present, and finally initializes hardware.

`bq256xx_hw_init()` maps the requested watchdog timeout to a register field, writes it, reads battery info from the charger power supply, falls back to variant defaults when battery info is missing, sets max limits, then programs input voltage limit, input current limit, charge current, precharge current, regulation voltage, termination current, and optional TS-ignore state.

`bq256xx_get_charger_property()` reads current hardware state under the mutex and maps VBUS/charge/fault bits into power-supply status, health, USB type, charge type, online state, and configured current/voltage values through chip callbacks. `bq256xx_set_charger_property()` routes writeable properties through the same callback table.

`bq256xx_irq_handler_thread()` reads new state, compares it with cached state, updates the cache, and calls `power_supply_changed()` when a real state change occurs. USB PHY notifier work currently only notifies on `USB_EVENT_NONE` and logs unexpected events.

## Dependencies

- I2C and regmap.
- Power-supply framework and battery-info parsing.
- USB PHY notifier API for optional OTG/USB event reporting.
- IRQ framework for charger status changes.
- Device property and ACPI/OF matching APIs.
- Workqueue support for USB notifier processing.

## Integration Points

- I2C IDs, OF compatibles, and ACPI IDs bind all supported bq256xx variants.
- Firmware properties include `ti,watchdog-timeout-ms`, `input-voltage-limit-microvolt`, `input-current-limit-microamp`, and optional `ti,no-thermistor`.
- Battery info supplies charge current/voltage max, precharge current, and charge termination current; missing info triggers variant defaults.
- The charger power supply is named `bq256xx-charger` and supports USB types SDP, CDP, DCP, ACA, and unknown. Reported USB type is narrower on chips without hardware USB detection.
- The battery power supply is named `bq256xx-battery` and reports configured max current/voltage.

## Risks

- `bq256xx_hw_init()` writes into `bat_info` even after non-ENOMEM failure from `power_supply_get_battery_info()`, which requires careful review because `bat_info` may not be valid on all failure paths.
- Health mapping checks `state.chrg_stat` for charge fault constants where `state.chrg_fault` appears intended, so charge fault health reporting may be wrong.
- Chip-specific voltage/current encodings are complex and table/formula based; boundary values near bq25611d/bq25618 thresholds are high risk.
- `bq256xx_array_parse()` can return `-1` for below-min values; callers generally clamp before use, but this contract should be preserved.
- USB notifier work is minimal and only notifies on `USB_EVENT_NONE`; OTG/ID behavior may be incomplete for platforms expecting mode switching.
- Cleanup resets the chip through `BQ256XX_REG_RST`, so driver removal can alter hardware charging state.

## Test/Build Signals

- Build coverage should include I2C, regmap, power-supply, USB PHY, OF, and ACPI.
- Probe tests should cover all match table variants, watchdog timeout validation, missing battery-info fallback, optional TS-ignore support, USB notifier registration, IRQ registration, and reset cleanup.
- Property tests should verify writable input current, input voltage, constant charge current/voltage, precharge current, termination current, charge type, and readback through per-chip callbacks.
- State tests should cover VBUS status to USB type mapping, charge status to power-supply status/charge type, watchdog/battery/charge/NTC fault health mapping, and IRQ state-change notifications.
- Boundary tests should focus on bq25601d voltage offset, bq25611d stepped/table voltage range, and bq25618/bq25619 high-current and voltage threshold encodings.
