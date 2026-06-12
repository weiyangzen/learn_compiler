# Research: sources/linux/drivers/power/supply/adc-battery-helper.c

## Purpose

`adc-battery-helper.c` provides shared capacity/status estimation for simple battery drivers that can measure voltage and current accurately but lack a full autonomous fuel gauge or temperature/resistance table. It exports helper properties, a polling worker, power-supply callbacks, and suspend/resume helpers.

## Important APIs and Data Structures

- `adc_battery_helper_properties[]` exports seven common properties: status, voltage now, OCV voltage, current now, capacity, present, and scope.
- `adc_battery_helper_init()` initializes a caller-embedded helper, validates required battery info, initializes work and locking, seeds internal resistance, and starts polling.
- `adc_battery_helper_get_property()` is a reusable `power_supply_desc.get_property` callback when `struct adc_battery_helper` is the first member of driver data.
- `adc_battery_helper_external_power_changed()` is a reusable external-power callback that reschedules polling after a settle delay.
- `adc_battery_helper_suspend()` and `adc_battery_helper_resume()` cancel and restart polling.
- The helper state itself is declared in `adc-battery-helper.h`; this file updates voltage/current, OCV, internal resistance, status, supply state, and capacity fields.

## Control Flow

Initialization records the power supply, voltage/current getter, and optional charge-finished GPIO. It initializes a mutex and devm-autocancel delayed work, then checks that `battery_info` has factory internal resistance, constant charge voltage, and an OCV table. It converts factory internal resistance from micro-ohms to milli-ohms, seeds the moving average, queues immediate work, and flushes it so initial values are available before probe returns.

The polling worker takes the mutex, calls the driver's combined voltage/current getter, stores the readings, estimates open-circuit voltage as measured voltage minus current times averaged internal resistance, updates an OCV moving average, queries external supply state, computes status, and converts averaged OCV to capacity using `power_supply_batinfo_ocv2cap()`. If current changed significantly and the battery is not near low voltage or a plug/unplug transition, it estimates internal resistance from voltage/current delta and folds non-outlier values into a moving average.

The worker reschedules itself every five seconds during the first 30 polls, then every 30 seconds. If status changed, it emits `power_supply_changed()`.

Property reads are mutex-protected to avoid racing the worker and to avoid reentrant voltage/current getter calls. `VOLTAGE_NOW` and `CURRENT_NOW` call the getter directly for fresh raw values, while OCV/capacity/status return cached estimates.

External power changes reschedule the worker after a one-second settle delay. Suspend cancels delayed work synchronously; resume restarts immediate polling and flushes the first run.

## Dependencies

- Caller must embed `struct adc_battery_helper` as the first member of driver data if using the provided callbacks directly.
- Caller must provide a combined `get_voltage_and_current_now()` callback returning voltage in microvolts and current in microamps with closely timed samples.
- `psy->battery_info` must include factory internal resistance, constant charge voltage max, and an OCV table.
- Optional `charge_finished` GPIO can override full detection while externally supplied.
- Uses power-supply battery-info helpers, GPIO consumer API, mutex cleanup guard, devm helper for delayed work, and `system_percpu_wq`.

## Integration Points

- Exported with `EXPORT_SYMBOL_GPL()` for use by other power-supply drivers.
- Designed to be wired directly into `power_supply_desc.properties`, `get_property`, `external_power_changed`, and device PM callbacks.
- Uses `power_supply_am_i_supplied()` to infer charging context from other supplies.
- Reports `POWER_SUPPLY_SCOPE_SYSTEM` and assumes a present system battery for the optional common properties.

## Risks

- The helper assumes the sign convention of current readings matches its status and OCV compensation logic; inverted current would invert charging/discharging decisions and OCV correction.
- Internal resistance learning is heuristic and rejects values outside a broad band around the current average; unusual battery behavior or noisy ADCs can skew estimates.
- Capacity estimation uses a fixed ambient temperature of 25 C for OCV conversion.
- `adc_battery_helper_resume()` assumes `dev_get_drvdata(dev)` points directly to the helper or to a containing struct whose first member is the helper.
- Required battery-info checks are strict; missing OCV or internal-resistance data makes init fail with `-ENODEV`.

## Test and Build Signals

- Built by `obj-$(CONFIG_ADC_BATTERY_HELPER) += adc-battery-helper.o`.
- Kconfig `ADC_BATTERY_HELPER` is a hidden tristate selected or depended on by users.
- Compile tests should include a user driver that imports the header and links exported symbols.
- Runtime validation should cover initial synchronous polling, property reads under concurrent polling, external-power settle behavior, charge-finished GPIO full detection, suspend/resume cancellation and restart, and capacity conversion with representative OCV tables.
