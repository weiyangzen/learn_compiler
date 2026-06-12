# Research: sources/linux/drivers/power/supply/ipaq_micro_battery.c

## Purpose
This file implements the battery and AC power-supply subdevice for the iPAQ Atmel micro companion controller. It periodically asks the microcontroller for battery and thermal-sensor data and exposes that cached state as `"main-battery"` and `"ac"` power supplies.

## Important APIs and Data Structures
`struct micro_battery` stores the parent `struct ipaq_micro`, a dedicated workqueue, delayed update work, and cached AC, chemistry, voltage, temperature, and status flag fields.

`micro_batt_get_property()` exposes technology, status, max design voltage, coarse capacity, temperature, and voltage. `micro_ac_get_property()` exposes only `ONLINE`. Chemistry and status mappings are based on microcontroller-defined byte values.

## Control Flow
`micro_batt_probe()` allocates state, gets the parent MFD data, creates a workqueue, initializes autocancel delayed work, queues an immediate update, then registers the battery and AC power supplies.

`micro_battery_work()` sends a synchronous `MSG_BATTERY` request, parses AC status, chemistry, voltage, and flags, then sends `MSG_THERMAL_SENSOR` and caches temperature. It requeues itself every `BATT_PERIOD` milliseconds. Suspend cancels the delayed work; resume queues it again.

## Dependencies
The driver depends on the platform bus, the `ipaq-micro` MFD interface, devm workqueue helpers, delayed work, and the power-supply class.

## Integration Points
The platform alias is `"ipaq-micro-battery"`, and source-local registration uses `module_platform_driver(micro_batt_device_driver)`. The parent iPAQ micro driver must provide `ipaq_micro_tx_msg_sync()` and parent drvdata.

## Risks
The worker only logs a short message if the battery response is shorter than expected, but still indexes response bytes. Cached values have no explicit locking against property reads. Capacity is very coarse, derived from three flag bits, and second-battery data is ignored. The global `micro_batt_power` and `micro_ac_power` pointers make the implementation less instance-safe.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, the platform alias, PM ops, and module metadata. Runtime signals include periodic microcontroller transactions, stable power-supply property reads after resume, and correct AC online transitions. No source-local test hooks exist.
