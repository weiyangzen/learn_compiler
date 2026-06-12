# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_hwmon.c

## Purpose
`core_hwmon.c` exposes Mellanox `mlxsw` platform temperature, fan, PWM, module, and gearbox telemetry through Linux hwmon sysfs devices. It creates a main-board hwmon device named `mlxsw` and dynamically creates per-linecard hwmon devices as line cards become active.

## Important APIs/Data Structures
- `struct mlxsw_hwmon` stores the `mlxsw_core`, bus info, and a flexible `line_cards[]` array of `struct mlxsw_hwmon_dev`.
- `struct mlxsw_hwmon_dev` owns a hwmon device, attribute group, generated `struct device_attribute` objects, per-slot state, sensor counts, and activation state.
- `struct mlxsw_hwmon_attr` links a sysfs attribute back to its hwmon device and logical sensor index.
- Public lifecycle: `mlxsw_hwmon_init()` and `mlxsw_hwmon_fini()`.
- Linecard callbacks: `mlxsw_hwmon_got_active()` and `mlxsw_hwmon_got_inactive()` are registered through `mlxsw_linecards_event_ops_register()`.

## Control Flow
Initialization queries `MGPIR` for slot count, allocates one hwmon area per main board plus linecard slot, initializes main-board ASIC sensors (`MTCAP`/`MTMP`), fans/PWMs (`MFCR`, `MFSM`, `FORE`, `MFSC`), module sensors (`MGPIR`, `MTMP`, `MTBR`), and gearbox sensors, then registers hwmon sysfs groups. Attribute reads synchronously query hardware registers and format values into sysfs buffers. Temperature history reset validates a write of `1`, queries `MTMP`, sets reset bits, and writes back. Linecard activation creates per-slot module and gearbox attributes and registers a separate hwmon device; inactivation unregisters it and resets the attribute counter.

## Dependencies
The file depends on Linux `hwmon`, `sysfs`, `device`, and SFP threshold constants. Internal dependencies are `core.h` for register access and linecard event registration, and `core_env.h` for module threshold helpers. It relies heavily on generated register pack/unpack helpers such as `mlxsw_reg_mtmp_pack()`, `mlxsw_reg_mfcr_unpack()`, and `mlxsw_reg_mgpir_unpack()`.

## Integration Points
The module integrates with the hwmon subsystem via `hwmon_device_register_with_groups()`. It subscribes to linecard state through `struct mlxsw_linecards_event_ops`, so reports for modular systems appear only when linecards are active. It shares environmental module data paths with thermal and minimal drivers through `core_env` helpers.

## Risks
The attribute count is statically bounded by maximum sensor/module/gearbox constants; mismatches with future hardware capabilities could overrun assumptions if not updated with register limits. Sysfs show/store paths perform direct register I/O, so slow or failing firmware affects reads. Gearbox index remapping relies on `module_sensor_max` being initialized before gearbox setup. Linecard failure paths log and return without marking active, but partially built attribute arrays are only reset on inactive or fresh allocation.

## Test/Build Signals
Useful build signals are successful compilation with `CONFIG_MLXSW_CORE` and `CONFIG_HWMON`. Runtime signals include creation of `/sys/class/hwmon/.../mlxsw*`, readable `temp*_input`, `fan*_input`, and `pwm*` attributes, successful `temp*_reset_history` writes with `1`, and linecard hwmon devices appearing/disappearing on active/inactive events.
