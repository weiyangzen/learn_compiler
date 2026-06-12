# Research: sources/linux/drivers/power/supply/test_power.c

## Purpose
This module implements synthetic AC, USB, and battery power supplies for testing the Linux power-supply class. It lets developers mutate visible power-supply properties through module parameters and also exercises the power-supply extension API.

## Important APIs and Data Structures
- `enum test_power_id` indexes `test_power_supplies[]` and descriptor/config arrays for `test_ac`, `test_battery`, and `test_usb`.
- Global state such as `ac_online`, `battery_status`, `battery_capacity`, `battery_current`, `battery_charge_behaviour`, and `battery_charge_types` backs property reads.
- `test_power_desc[]` defines power-supply descriptors, including writable charge behavior/type bitmasks on the battery descriptor.
- `struct power_supply_ext test_power_battery_ext` adds extension properties for time-to-empty-now, manufacture year, and max temperature.
- `struct battery_property_map` maps human-readable module parameter strings to power-supply enum values.

## Control Flow
`test_power_init()` registers all three synthetic supplies, then registers the battery extension. Property callbacks read from module globals; writable battery properties validate against descriptor bitmasks before changing global state. Module parameter setters parse string or integer input, update globals, and call `power_supply_changed()` once initialization has completed. Toggling `battery_extension` registers or unregisters the extension dynamically. Module exit sends changed events, sleeps for 10 seconds to expose removal behavior, then unregisters supplies.

## Dependencies
The module depends on the power-supply core, kernel module parameter APIs, `UTS_RELEASE`, and basic delay support. It has no hardware dependencies.

## Integration Points
The AC and USB synthetic supplies declare `test_battery` as a supplied device. Test consumers can read `/sys/class/power_supply/test_*`, change module parameters, and observe uevents. The extension path integrates with `power_supply_register_extension()` and `power_supply_get_property_direct()`.

## Risks
Several parameter getters use `map_ac_online` even for status, health, present, and technology, which can report `"unknown"` for otherwise valid non-AC values. The global mutable state is not protected by locks, acceptable for a test module but not a production pattern. The exit path intentionally sleeps after uevent emission, which is useful for observation but can surprise automated unload flows.

## Test and Build Signals
Successful module build validates descriptor, extension, and module-parameter API compatibility. Runtime signals include registering three supplies, changing module parameters and seeing uevents, writing valid and invalid charge behavior/type values, and toggling the battery extension without warnings.
