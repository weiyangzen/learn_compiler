# Research: sources/linux/drivers/macintosh/windfarm_core.c

## Purpose
`windfarm_core.c` is the central registry and scheduler for PowerMac Windfarm thermal control. It owns the global lists of `wf_control` fan/actuator objects and `wf_sensor` measurement objects, exposes their values through sysfs on a shared `platform_device` named `windfarm`, and runs the once-per-second control-loop thread used by machine-specific clients.

## Important APIs/Data Structures
The exported API is `wf_register_control()`, `wf_unregister_control()`, `wf_get_control()`, `wf_put_control()`, `wf_register_sensor()`, `wf_unregister_sensor()`, `wf_get_sensor()`, `wf_put_sensor()`, `wf_register_client()`, `wf_unregister_client()`, `wf_set_overtemp()`, and `wf_clear_overtemp()`. Internally it uses `wf_controls`, `wf_sensors`, `wf_lock`, `wf_client_list`, `wf_client_count`, `wf_overtemp`, and `wf_thread`. Sensor/control lifetime is managed with embedded `kref`s and module references from each object's `ops->owner`.

## Control Flow
Module init registers the `windfarm` platform device. Control and sensor providers register objects; the core rejects duplicate names, creates sysfs attributes, and notifies clients with `WF_EVENT_NEW_CONTROL` or `WF_EVENT_NEW_SENSOR`. When the first client registers, `wf_start_thread()` starts `kwindfarm`; each second `wf_thread_func()` emits `WF_EVENT_TICK`. If overtemperature remains set, the thread invokes `/sbin/critical_overtemp` after roughly 10 seconds and powers off after roughly 30 seconds.

## Dependencies
The file depends on `windfarm.h`, Linux kthreads, notifier chains, sysfs device attributes, `platform_device`, reboot/poweroff hooks, freezer support, and module reference helpers.

## Integration Points
Machine policy modules register notifier blocks and react to new objects and ticks. Sensor/control provider modules call the registration APIs and implement `wf_sensor_ops` or `wf_control_ops`. The sysfs attributes allow direct observation and debug writes for controls.

## Risks
`wf_register_control()` calls `kref_init()` twice on the same object, which is redundant and worth checking in build-review contexts. Sysfs attribute lifetime is called out in comments as imperfect, and unregister paths do not remove device files before dropping references. Overtemperature handling invokes usermode and then hard poweroff from the scheduler thread, so false positives have high impact.

## Test/Build Signals
A useful build signal is any configuration that compiles Windfarm modules and includes `windfarm.h`. Runtime signals are creation of `/sys/devices/platform/windfarm/*`, `kwindfarm` activity after a client registers, notifier delivery to platform policy modules, and overtemperature log messages followed by critical helper/poweroff behavior under forced fault testing.
