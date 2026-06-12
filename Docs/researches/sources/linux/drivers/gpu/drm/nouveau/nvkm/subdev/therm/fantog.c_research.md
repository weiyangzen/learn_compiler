# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fantog.c

## Purpose
Implements the GPIO toggle fan backend using timer alarms to synthesize duty cycles.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `nvkm_fantog_update`, `nvkm_fantog_alarm`, `nvkm_fantog_get`, `nvkm_fantog_set`, `nvkm_fantog_create`.
- Static tables/objects visible in this file: none detected.
- Struct types referenced: `nvkm_fantog`, `nvkm_fan`, `nvkm_alarm`, `dcb_gpio_func`, `nvkm_therm`, `nvkm_device`, `nvkm_timer`, `nvkm_gpio`.

## Control Flow
- Generation files expose callbacks such as `nvkm_fantog_update`, `nvkm_fantog_alarm`, `nvkm_fantog_get`, `nvkm_fantog_set`, `nvkm_fantog_create` through `struct nvkm_therm_func`.
- Runtime control is callback-driven: constructors select register programming functions, then the common thermal core calls into them for PWM, sensor, interrupt, alarm, and clock-gating operations.

## Dependencies
- Includes visible in this file: `priv.h`, `subdev/gpio.h`, `subdev/timer.h`.
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for therm operations without timeout, fault, or warning logs.
