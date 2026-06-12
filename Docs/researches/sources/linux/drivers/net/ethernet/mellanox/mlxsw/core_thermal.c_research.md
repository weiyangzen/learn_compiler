# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_thermal.c

## Purpose
`core_thermal.c` connects `mlxsw` temperature sensors and PWM fan control to the Linux thermal framework. It creates the main ASIC thermal zone, module and gearbox thermal zones, cooling devices for active PWMs, and dynamic thermal zones for active linecards.

## Important APIs/Data Structures
- `struct mlxsw_thermal` stores core/bus pointers, main thermal zone, PWM cooling devices, default trips/cooling states, and flexible linecard areas.
- `struct mlxsw_thermal_area` groups module and gearbox thermal-zone arrays for a slot.
- `struct mlxsw_thermal_module` represents a module or gearbox thermal zone with trip tables and slot/module identity.
- `struct mlxsw_thermal_cooling_device` maps a thermal cooling device to a PWM index.
- Public lifecycle: `mlxsw_thermal_init()` and `mlxsw_thermal_fini()`.

## Control Flow
Initialization queries slot count, allocates per-slot thermal areas, copies default trip and cooling-state tables, probes active tachometers/PWMs through `MFCR`, clears minimum fan RPM limits through `MFSL`, registers one cooling device per active PWM, registers the main `mlxsw` thermal zone, creates main-board module and gearbox zones, registers linecard event callbacks, and enables the main zone. Thermal-zone reads query `MTMP` for ASIC, module, or gearbox sensor indexes. Cooling state reads and writes query/write `MFSC` and map thermal states 0-10 to PWM duty 0-255, clamping minimum write state to `MLXSW_THERMAL_MIN_STATE`.

## Dependencies
The file depends on Linux thermal APIs, SFP constants, and internal `core.h`/`core_env.h` register interfaces. It uses `MGPIR` for module/gearbox topology, `MTMP` for temperatures, `MFCR` for active fans/PWMs, `MFSL` for fan speed limits, and `MFSC` for PWM duty.

## Integration Points
The thermal framework calls `should_bind` and `get_temp` handlers. Cooling devices are registered as `mlxsw_fan`, and the code also allows binding to external `mlxreg_fan` and `emc2305` cooling devices. Linecard thermal zones are added and removed through the shared linecard event API, parallel to hwmon linecard handling.

## Risks
Thermal policy depends on static default trip points and cooling ranges; hardware-specific requirements outside these defaults need additional profile data. External cooling binding returns index zero, which is intentional but means external devices share the same cooling-state limits. Error unwinds must unregister zones and cooling devices in reverse order to avoid thermal core references to freed state. Register I/O failures directly affect thermal polling and fan control.

## Test/Build Signals
Build requires the thermal framework and `mlxsw` core register helpers. Runtime signals include thermal zones named `mlxsw`, `mlxsw-module<N>`, `mlxsw-gearbox<N>`, and linecard variants `mlxsw-lc<S>-module<N>` / `mlxsw-lc<S>-gearbox<N>`, plus cooling devices named `mlxsw_fan`. Fan PWM changes should be visible through `MFSC`/thermal cooling state, and linecard zones should appear only while slots are active.
