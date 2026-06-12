# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/temp.c

## Purpose
Implements thermal sensor threshold state, safety checks, shutdown work, event dispatch, sensor init/fini, and polling alarm programming.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_therm_temp_safety_checks`, `nvkm_therm_sensor_set_threshold_state`, `nvkm_therm_sensor_get_threshold_state`, `nv_poweroff_work`, `nvkm_therm_sensor_event`, `nvkm_therm_threshold_hyst_polling`, `alarm_timer_callback`, `nvkm_therm_program_alarms_polling`, `nvkm_therm_sensor_init`, `nvkm_therm_sensor_fini`, `nvkm_therm_sensor_preinit`, `nvkm_therm_sensor_ctor`.
- Static tables/objects visible in this file: none detected.
- Struct types referenced: `nvkm_therm`, `nvbios_therm_sensor`, `work_struct`, `nvkm_subdev`, `nvbios_therm_threshold`, `nvkm_alarm`, `nvkm_timer`, `nvkm_bios`.

## Control Flow
- Sensor init seeds threshold state and schedules polling when hardware alarms are unavailable; event delivery updates state and notifies the thermal core.
- Safety checks compare current temperature against configured limits and may schedule poweroff work on critical conditions.

## Dependencies
- Includes visible in this file: `priv.h`.
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.
- Critical-temperature handling schedules shutdown work, so missed state transitions have system-level consequences.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for therm operations without timeout, fault, or warning logs.
