# Research: sources/linux/drivers/iio/common/hid-sensors/hid-sensor-trigger.c

## Purpose
This file provides common trigger, kfifo buffer, power-state, report-latency sysfs, and PM handling for HID sensor IIO drivers.

## Important APIs/Data Structures
Exported APIs are `hid_sensor_power_state()`, `hid_sensor_setup_trigger()`, `hid_sensor_remove_trigger()`, and `hid_sensor_pm_ops` in namespace `IIO_HID`. Internal buffer ops power the sensor on during buffer enable and off during buffer disable. FIFO attributes expose `hwfifo_timeout` and `hwfifo_enabled` when batch mode is supported.

## Control Flow
`hid_sensor_setup_trigger()` configures kfifo buffering, creates/registers an IIO trigger for compatibility with userspace, initializes runtime PM/autosuspend, and stores `hid_sensor_common` as IIO driver data. Power transitions open/close the HID sensor hub, set HID power/report state features, and delay after enabling based on poll interval. Resume schedules work to restore poll, hysteresis, latency, and requested power state.

## Dependencies
It depends on HID sensor hub APIs, IIO kfifo/trigger/buffer APIs, runtime PM, workqueues, and attribute helpers from `IIO_HID_ATTRIBUTES`.

## Integration Points
HID IIO sensor drivers call setup/remove during probe/remove and use `hid_sensor_pm_ops` in their platform drivers. The trigger module imports the attribute namespace to read/write latency and polling state.

## Risks
Power reference counting uses atomics and runtime PM; mismatched enable/disable paths can leave sensors powered or inaccessible. A trigger is retained for userspace compatibility even though kfifo buffering is used. Workqueue restoration must not race with removal; `cancel_work_sync()` handles teardown.

## Test/Build Signals
Build should resolve namespace imports and export PM ops. Runtime validation includes buffer enable/disable, runtime autosuspend/resume, report latency sysfs, batch-mode FIFO attributes, system suspend/resume restoration, and trigger presence for `iio-sensor-proxy`.
