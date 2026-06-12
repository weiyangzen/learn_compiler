# Research: sources/linux/drivers/macintosh/windfarm.h

## Purpose
`windfarm.h` defines the common object model and client notification API for PowerMac Windfarm thermal-control drivers.

## Important APIs/Data Structures
- `struct wf_control_ops` and `struct wf_control` describe controllable cooling devices such as fans.
- `struct wf_sensor_ops` and `struct wf_sensor` describe readable thermal/power sensors.
- Registration/lifetime APIs include `wf_register_control()`, `wf_unregister_control()`, `wf_get_control()`, `wf_put_control()`, `wf_register_sensor()`, `wf_unregister_sensor()`, `wf_get_sensor()`, and `wf_put_sensor()`.
- Inline helpers wrap control set/get/min/max and sensor get operations.
- Events `WF_EVENT_NEW_CONTROL`, `WF_EVENT_NEW_SENSOR`, `WF_EVENT_OVERTEMP`, `WF_EVENT_NORMALTEMP`, and `WF_EVENT_TICK` define notifier semantics.

## Control Flow
The header has inline call-through helpers only. Control and sensor objects are registered with the Windfarm core, reference counted with `kref`, exposed with device attributes, and observed through notifier clients. Overtemperature APIs maintain a refcounted overtemp condition in the core.

## Dependencies
It depends on kernel `kref`, lists, modules, notifier blocks, and device attributes. Implementations live in other Windfarm source files outside this work item.

## Integration Points
Windfarm sensor drivers, including `windfarm_ad7417_sensor.c`, register `wf_sensor` objects through this interface. Control-loop drivers register notifier clients and consume new sensor/control and tick events.

## Risks
Notifier callbacks except tick are documented as running with an internal mutex held, so callers can deadlock if they call core routines directly. The lifetime rules mean owners must not touch an object after unregister unless they hold a reference.

## Test/Build Signals
Build signal is successful inclusion by Windfarm control/sensor modules. Runtime validation comes from sensors/controls appearing through Windfarm core sysfs, correct kref release callbacks, and notifier clients reacting to new objects and overtemperature events.
