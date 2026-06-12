# Research: sources/linux/drivers/power/supply/adc-battery-helper.h

## Purpose

`adc-battery-helper.h` declares the public interface and state layout for the ADC battery helper. It lets simple battery drivers embed helper state and reuse common power-supply and PM callbacks implemented in `adc-battery-helper.c`.

## Important APIs and Data Structures

- `ADC_BAT_HELPER_MOV_AVG_WINDOW_SIZE` defines the OCV and internal-resistance moving average window size as eight samples.
- `adc_battery_helper_get_func` is the driver-provided callback type for sampling voltage and current together.
- `struct adc_battery_helper` contains the associated `power_supply`, optional charge-finished GPIO, delayed work, mutex, getter callback, OCV and resistance sample windows, polling indexes and counts, averaged OCV/resistance, latest voltage/current, capacity, status, and supplied flag.
- `adc_battery_helper_properties` is declared as the shared property array.
- `ADC_HELPER_NUM_PROPERTIES` documents the array length for callers that need a compile-time constant.
- Function declarations cover initialization, property get, external power change, suspend, and resume.

## Control Flow

This header does not implement control flow, but its layout controls how callers use the helper. The comment states that `struct adc_battery_helper` must be the first member of a battery driver's private data when callers use the helper callbacks directly, because those callbacks cast `power_supply_get_drvdata()` or `dev_get_drvdata()` to `struct adc_battery_helper`.

The combined voltage/current getter is deliberately a single callback so a driver can sample both values as close together in time as its hardware allows. That timing matters because the implementation uses the pair to estimate open-circuit voltage and internal resistance.

## Dependencies

- Includes Linux mutex and workqueue headers because the struct embeds `struct mutex` and `struct delayed_work`.
- Forward-declares `struct power_supply` and `struct gpio_desc`.
- Requires the power-supply property enum types from including contexts; implementation users normally include Linux power-supply headers before or alongside this header.

## Integration Points

- Included by `adc-battery-helper.c` and by battery drivers that want to delegate common ADC-based capacity/status behavior.
- The exported property array can be used directly in a `struct power_supply_desc`.
- The callback declarations map directly to power-supply `get_property` and `external_power_changed` hooks and device PM hooks.

## Risks

- The first-member requirement is an ABI-style constraint for in-kernel users; violating it causes invalid casts in the reusable callbacks.
- `ADC_HELPER_NUM_PROPERTIES` must stay synchronized with the implementation array; the C file has a static assertion for that side, but users still rely on this macro.
- The struct is not opaque, so external drivers can accidentally mutate fields that the helper implementation expects to own.
- The getter callback contract requires units and close sample timing but cannot enforce either at compile time.

## Test and Build Signals

- This header is compiled indirectly when `CONFIG_ADC_BATTERY_HELPER` or any user driver includes it.
- API validation should build at least one helper consumer using `adc_battery_helper_properties`, the direct callbacks, and an embedding struct with the helper as its first member.
- Tests should verify the header and implementation remain synchronized when property counts or struct assumptions change.
