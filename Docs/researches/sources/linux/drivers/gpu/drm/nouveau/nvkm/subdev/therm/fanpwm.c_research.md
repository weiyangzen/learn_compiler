# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/fanpwm.c

## Purpose
Implements the PWM-backed fan helper that translates percentage duty into PWM numerator/denominator programming.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `nvkm_fanpwm_get`, `nvkm_fanpwm_set`, `nvkm_fanpwm_create`.
- Static tables/objects visible in this file: none detected.
- Struct types referenced: `nvkm_fanpwm`, `nvkm_fan`, `dcb_gpio_func`, `nvkm_therm`, `nvkm_device`, `nvkm_gpio`, `nvkm_bios`, `nvbios_therm_fan`.

## Control Flow
- Generation files expose callbacks such as `nvkm_fanpwm_get`, `nvkm_fanpwm_set`, `nvkm_fanpwm_create` through `struct nvkm_therm_func`.
- Runtime control is callback-driven: constructors select register programming functions, then the common thermal core calls into them for PWM, sensor, interrupt, alarm, and clock-gating operations.

## Dependencies
- Includes visible in this file: `priv.h`, `core/option.h`, `subdev/bios.h`, `subdev/bios/fan.h`, `subdev/gpio.h`.
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for therm operations without timeout, fault, or warning logs.
