# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/ic.c

## Purpose
Constructs optional external thermal/fan-control IC state from board metadata and supported sensor chips.

## Important APIs and Data Structures
- Functions/entry points visible in this file: `files`, `nvkm_therm_ic_ctor`.
- Static tables/objects visible in this file: `nv_board_infos`.
- Struct types referenced: `nvkm_i2c_bus`, `i2c_board_info`, `nvkm_therm`, `nvbios_therm_sensor`, `i2c_client`, `nvkm_i2c_bus_probe`, `nvkm_device`, `nvkm_bios`, `nvkm_i2c`, `nvbios_extdev_func`.

## Control Flow
- Generation files expose callbacks such as `files`, `nvkm_therm_ic_ctor` through `struct nvkm_therm_func`.
- Runtime control is callback-driven: constructors select register programming functions, then the common thermal core calls into them for PWM, sensor, interrupt, alarm, and clock-gating operations.

## Dependencies
- Includes visible in this file: `priv.h`, `subdev/bios/extdev.h`, `subdev/i2c.h`.
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.

## Test and Build Signals
- Build signal is successful compilation/linkage of the chip-specific object selected by its Kbuild/Kconfig path.
- Runtime signal is successful Nouveau subdevice probe plus exercised callbacks for therm operations without timeout, fault, or warning logs.
