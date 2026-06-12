# Research: sources/linux/arch/powerpc/platforms/powernv/opal-sensor-groups.c

## Purpose
`opal-sensor-groups.c` publishes OPAL sensor-group controls to sysfs and exports a helper for enabling/disabling sensor groups through async OPAL calls.

## Important APIs/Data Structures
- `struct sg_attr`: per-operation sysfs attribute tied to a firmware handle.
- `struct sensor_group`: holds group name, sysfs attribute group, and backing attributes.
- `sensor_group_enable()`: exported GPL symbol for enable/disable requests via `opal_sensor_group_enable()`.
- `sg_store()`: current sysfs operation for `clear`.
- `ops_info[]`: maps OPAL operation ids to sysfs attribute names and handlers.

## Control Flow
- `opal_sensor_groups_init()` finds `ibm,opal-sensor-group`, allocates one `sensor_group` per child, creates `sensor_groups` under `opal_kobj`, then scans child `ops`.
- Supported ops are counted by `get_nr_attrs()`, converted to attributes by `add_attr_group()`, and attached as named sysfs groups using `sensor-group-id` as the control handle.
- Runtime sysfs writes currently accept only `1` to trigger `opal_sensor_group_clear()`.
- `sensor_group_enable()` is a non-sysfs helper using the same async token/wait pattern.

## Dependencies
- OPAL async completion and sensor-group firmware calls.
- Linux OF, sysfs, mutexes, and dynamic allocation.

## Integration Points
- Invoked from `opal_init()`.
- User-facing interface appears under `/sys/firmware/opal/sensor_groups`.
- Other kernel consumers can call the exported `sensor_group_enable()`.

## Risks
- Supported operations are hard-coded in `ops_info`; unsupported DT ops are ignored silently.
- Cleanup after partial sysfs construction is coarse and can leave previously created groups behind until kobject teardown.
- Sysfs writes only validate that the input integer equals `1`; all other semantics rely on firmware.

## Test/Build Signals
- Sysfs group creation per DT child is the primary runtime signal.
- The exported symbol allows in-kernel callers to exercise group enable/disable without using sysfs.
