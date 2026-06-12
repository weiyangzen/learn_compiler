# Research: sources/linux/include/linux/powercap.h

## Purpose
Defines the power capping framework API for registering control types, hierarchical power zones, constraints, callbacks, and sysfs-visible power/energy controls.

## Important APIs/data structures
`struct powercap_control_type_ops`, `struct powercap_zone_ops`, and `struct powercap_zone_constraint_ops` declare callbacks for enable state, energy/power readings, power limits, time windows, min/max values, names, and release. `struct powercap_control_type`, `struct powercap_zone`, and `struct powercap_zone_constraint` are framework objects. Helpers include `POWERCAP_GET_DEV()`, `powercap_set_zone_data()`, `powercap_get_zone_data()`, `powercap_register_control_type()`, `powercap_unregister_control_type()`, `powercap_register_zone()`, and `powercap_unregister_zone()`.

## Control flow
Client drivers register a control type, register one or more zones under it or under parent zones, provide callbacks and constraints, expose sysfs controls, then unregister children before parents.

## Dependencies
Depends on device core, IDR allocation, mutex/list infrastructure, sysfs attributes, and callback implementations supplied by client drivers.

## Integration points
Used by RAPL-like power limit drivers and other hardware that reports energy/power and accepts limits. It maps driver callbacks into a common class-device/sysfs hierarchy.

## Risks
Mandatory constraint callbacks must be non-NULL when constraints are exposed. Parent/child unregister order is strict. Client-owned vs framework-allocated memory depends on the `allocated` flag and release callbacks.

## Test/build signals
Build powercap clients. Runtime tests should verify sysfs hierarchy, zone registration/unregistration order, limit set/get, energy counter reads/resets, enable toggles, and release callbacks.
