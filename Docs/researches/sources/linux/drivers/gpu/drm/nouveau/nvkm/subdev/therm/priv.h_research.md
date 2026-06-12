# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/priv.h

## Purpose
Defines the private Nouveau thermal interfaces for fan state, sensor helpers, PWM callbacks, clock gating, and constructors.

## Important APIs and Data Structures
- Macros/constants: `__NVTHERM_PRIV_H__`, `nvkm_therm`.
- Struct types referenced or declared: `nvkm_therm`, `nvkm_therm_func`, `nvkm_device`, `nvkm_fan`, `nvbios_therm_fan`, `nvbios_perf_fan`, `nvkm_alarm`, `dcb_gpio_func`, `nvkm_therm_clkgate_pack`.
- Function declarations/entry contracts are provided through the private subsystem header text.

## Control Flow
- This header is primarily a compile-time contract: included C files consume the function-table types, helper declarations, macros, and register constants it defines.
- There is no runtime branch body here; control flow is indirect through callbacks or constants declared in the header.

## Dependencies
- Includes visible in this file: `subdev/therm.h`, `subdev/bios.h`, `subdev/bios/extdev.h`, `subdev/bios/gpio.h`, `subdev/bios/perf.h`.
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.

## Test and Build Signals
- Build signal is successful compilation of all listed source files that include or rely on this private contract.
- Interface signal is that callback-table initializers still match the declared structure fields.
