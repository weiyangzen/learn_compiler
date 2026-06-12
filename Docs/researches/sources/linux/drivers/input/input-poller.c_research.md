# Research: sources/linux/drivers/input/input-poller.c

## Purpose

`input-poller.c` provides a standard polling helper for input devices whose hardware is sampled periodically instead of interrupt-driven. It owns delayed-work scheduling, poll interval sysfs attributes, and public setup/tuning APIs.

## Important APIs/Data Structures

- `struct input_dev_poller` stores the poll callback, interval/min/max values, owning `input_dev`, and delayed work item.
- `input_setup_polling()` allocates and attaches a poller to an input device.
- `input_set_poll_interval()`, `input_set_min_poll_interval()`, `input_set_max_poll_interval()`, and `input_get_poll_interval()` are exported driver APIs.
- `input_dev_poller_finalize()`, `input_dev_poller_start()`, and `input_dev_poller_stop()` are private declarations used by input core.
- `input_poller_attribute_group` exposes `poll`, `min`, and `max` sysfs attributes when a poller exists.

## Control Flow

A driver calls `input_setup_polling()` with a poll function, then optionally sets interval bounds. During `input_register_device()`, input core finalizes defaults: absent interval becomes 500 ms and absent max becomes the current interval. When the input device is opened and enabled, input core calls `input_dev_poller_start()`, which performs an immediate poll and queues delayed work if polling is enabled.

Each delayed work callback calls the driver's poll function and requeues itself using the current interval. Long intervals are rounded with `round_jiffies_relative()`. Sysfs writes to `poll` parse a new interval, validate it against min/max, update it under the input device mutex, and restart delayed work when the device is active. Stop cancels delayed work synchronously.

## Dependencies

The file depends on input core state, delayed work, `system_freezable_wq`, jiffies, mutex guards, sysfs attributes, and allocation helpers.

## Integration Points

Polling drivers such as simple I2C gamepads call these APIs instead of managing their own workqueues. Input core starts and stops polling based on open count, inhibit state, and device unregister. Sysfs lets users tune polling rates under the input device.

## Risks

Drivers must call `input_setup_polling()` before setting intervals; otherwise setters only log an error and do nothing. A zero interval disables polling, so sysfs writes can stop event generation. Poll callbacks must tolerate being called immediately on open and repeatedly from a freezable workqueue. Interval changes race with active work unless the input mutex and synchronous cancellation are preserved.

## Test/Build Signals

Build signals include exported symbol resolution for polling drivers. Runtime signals include `poll/min/max` sysfs files appearing only for polled devices, immediate poll on open, no polling after close or inhibit, interval validation returning `-EINVAL`, and delayed work cancellation during unregister.
