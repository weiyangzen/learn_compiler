# Research: sources/linux/drivers/hid/hid-input-test.c

## Purpose
`hid-input-test.c` contains KUnit tests for HID input battery handling helpers. It verifies charge-status updates from HID usages and power-supply status reporting based on battery state.

## Important APIs/data structures
The tests allocate `struct hid_battery`, `struct hid_device`, and `struct power_supply` with KUnit allocation helpers. `hid_test_input_update_battery_charge_status()` calls `hidinput_update_battery_charge_status()`. `hid_test_input_get_battery_property()` calls `hidinput_get_battery_property()` for `POWER_SUPPLY_PROP_STATUS`. `hid_input_tests[]` and `hid_input_test_suite` register the suite named `hid_input`.

## Control flow
KUnit runs each test case. The first test verifies an unrelated usage is not handled and leaves status unknown, then verifies `HID_BAT_CHARGING` value 0 maps to discharging and value 1 maps to charging. The second test constructs minimal battery/power-supply state and verifies unknown battery status forces `POWER_SUPPLY_STATUS_UNKNOWN`, while reported battery status returns the stored charging/discharging state.

## Dependencies
The file depends on KUnit, HID input battery helper definitions available in the test build context, and power-supply status constants.

## Integration points
It integrates with the kernel KUnit framework through `kunit_test_suite(hid_input_test_suite)`. It is a direct test companion for HID input battery logic rather than a runtime HID driver.

## Risks
The tests allocate minimal structures and set only fields needed by the tested helpers, so they may miss interactions with fully initialized HID devices or power supplies. They cover status behavior, not capacity, online state, query side effects, or registration paths.

## Test/build signals
Build requires KUnit and the HID input test target. Passing signals are the two KUnit cases in suite `hid_input`. Useful additions would cover more HID battery usages, `avoid_query` variations, non-status power-supply properties, and invalid property requests.
