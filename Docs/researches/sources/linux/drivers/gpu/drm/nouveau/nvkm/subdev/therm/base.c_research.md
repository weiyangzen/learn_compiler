# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/base.c

## Purpose
Implements the common Nouveau thermal subdevice core, including policy updates, trip handling, fan control mode routing, init/fini, and constructor setup.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_therm_update_trip`, `nvkm_therm_compute_linear_duty`, `nvkm_therm_update_linear`, `nvkm_therm_update_linear_fallback`, `nvkm_therm_update`, `nvkm_therm_cstate`, `nvkm_therm_alarm`, `nvkm_therm_fan_mode`, `nvkm_therm_attr_get`, `nvkm_therm_attr_set`, `nvkm_therm_clkgate_enable`, `nvkm_therm_clkgate_fini`, `nvkm_therm_clkgate_oneinit`, and 8 more.
- Static tables/objects visible in this file: `nvkm_therm`.
- Struct types referenced: `nvkm_therm`, `nvbios_therm_trip_point`, `nvkm_subdev`, `nvkm_timer`, `nvkm_alarm`, `nvkm_device`, `nvkm_therm_clkgate_pack`, `nvkm_subdev_func`, `nvkm_therm_func`.

## Control Flow
- Init constructs fan/sensor support, initializes them, and schedules policy updates; fini cancels fan/sensor activity and restores hardware state.
- Temperature updates compute trip state and linear fan duty, while attribute calls route user requests into the fan and sensor helper layers.

## Dependencies
- Includes visible in this file: `priv.h`, `core/option.h`, `subdev/pmu.h`.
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
