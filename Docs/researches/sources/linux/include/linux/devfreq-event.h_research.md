# Research: sources/linux/include/linux/devfreq-event.h

## Purpose
`devfreq-event.h` declares the devfreq-event framework, which provides raw utilization/event counters to devfreq devices and governors.

## Important APIs/data structures
`struct devfreq_event_dev` represents an event device with list node, registered device, mutex, enable count, and descriptor. `struct devfreq_event_data` carries `load_count` and `total_count`. `struct devfreq_event_ops` defines optional enable/disable/reset and mandatory set/get callbacks. `struct devfreq_event_desc` names the event, carries an event type and private driver data, and points to ops.

Enabled APIs include event enable/disable/status, set/get/reset, phandle lookup/count, add/remove, devm add/remove, and `devfreq_event_get_drvdata()`. Disabled builds return `-EINVAL`, false, `ERR_PTR(-EINVAL)`, or NULL.

## Control flow
Providers register event devices with descriptors. Consumers locate them by phandle, enable them, set the event type if needed, periodically read load/total counts, and reset or disable them around use.

## Dependencies
The header depends on the driver core device model and list/mutex types via `linux/device.h`. It is gated by `CONFIG_PM_DEVFREQ_EVENT`.

## Integration points
It bridges hardware counters, device tree phandles, and devfreq governors that need utilization data but do not read device registers directly.

## Risks
`get_event` and `set_event` are mandatory in the ops contract; missing callbacks will break providers. Enable counts must remain balanced. Disabled stubs return errors, so consumers must handle absent framework support.

## Test/build signals
Build signals include providers/consumers compiling with `CONFIG_PM_DEVFREQ_EVENT` enabled and disabled. Runtime signals include phandle lookup, balanced enable/disable, counter reads, reset behavior, and correct private data retrieval.
