# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/therm/Kbuild

## Purpose
Declares the thermal subsystem object list, including fan helpers, temperature helpers, and generation-specific backends.

## Important APIs and Data Structures
- Build entries: `nvkm-y += nvkm/subdev/therm/base.o`, `nvkm-y += nvkm/subdev/therm/fan.o`, `nvkm-y += nvkm/subdev/therm/fannil.o`, `nvkm-y += nvkm/subdev/therm/fanpwm.o`, `nvkm-y += nvkm/subdev/therm/fantog.o`, `nvkm-y += nvkm/subdev/therm/ic.o`, `nvkm-y += nvkm/subdev/therm/temp.o`, `nvkm-y += nvkm/subdev/therm/nv40.o`, `nvkm-y += nvkm/subdev/therm/nv50.o`, `nvkm-y += nvkm/subdev/therm/g84.o`, and 7 more.
- Data shape is declarative Kbuild syntax rather than runtime C/Rust structures.

## Control Flow
- The file is declarative: Kbuild evaluates the listed object assignments and conditional lines to choose which objects enter the driver build.
- Important build lines visible here are `nvkm-y += nvkm/subdev/therm/base.o`, `nvkm-y += nvkm/subdev/therm/fan.o`, `nvkm-y += nvkm/subdev/therm/fannil.o`, `nvkm-y += nvkm/subdev/therm/fanpwm.o`, `nvkm-y += nvkm/subdev/therm/fantog.o`, `nvkm-y += nvkm/subdev/therm/ic.o`, `nvkm-y += nvkm/subdev/therm/temp.o`, `nvkm-y += nvkm/subdev/therm/nv40.o`, and 9 more.

## Dependencies
- Depends on Nouveau thermal, BIOS GPIO/perf data, timer alarms, and register helpers visible through the private thermal contract.

## Integration Points
- Integrates with Nouveau thermal management, fan control, temperature monitoring, alarm scheduling, and optional clock-gating setup.
- Chip-specific backends plug into the common `nvkm_therm_func` callback surface.

## Risks
- Thermal paths affect hardware safety and noise; incorrect thresholds, PWM math, or fan mode transitions can overheat hardware or force unstable fan behavior.

## Test and Build Signals
- Build signal is that the expected objects are present in the compiled driver for the enabled configuration.
- Review signal is matching object names to the source files in this report set without introducing unrelated build coverage.
