# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fan.c

## Purpose
Implements common fan mode management, alarm scheduling, BIOS/performance table parsing, fan get/set entry points, and user override behavior.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_fan_alarm`, `nvkm_therm_fan_get`, `nvkm_therm_fan_set`, `nvkm_therm_fan_sense`, `nvkm_therm_fan_user_get`, `nvkm_therm_fan_user_set`, `nvkm_therm_fan_set_defaults`, `nvkm_therm_fan_safety_checks`, `nvkm_therm_fan_init`, `nvkm_therm_fan_fini`, `nvkm_therm_fan_ctor`.
- Static tables/objects visible in this file: none detected.
- Struct types referenced: `nvkm_fan`, `nvkm_therm`, `nvkm_subdev`, `nvkm_timer`, `nvkm_alarm`, `nvkm_device`, `nvkm_gpio`, `nvkm_bios`, `dcb_gpio_func`.

## Control Flow
- Fan construction selects a backend from BIOS GPIO/perf information; runtime mode changes switch between disabled, automatic, and user-controlled fan policies.
- Alarm callbacks poll temperature and reschedule fan updates, while get/set helpers lock the fan state around hardware access.

## Dependencies
- Includes visible in this file: `priv.h`, `subdev/bios/fan.h`, `subdev/gpio.h`, `subdev/timer.h`.
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for therm operations without timeout, fault, or warning logs.
