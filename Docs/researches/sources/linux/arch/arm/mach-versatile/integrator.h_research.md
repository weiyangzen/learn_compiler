# Research: sources/linux/arch/arm/mach-versatile/integrator.h

## Purpose
- Contains ARM machine support logic for `integrator.h` within `sources/linux/arch/arm/mach-versatile`.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `integrator_init_early, integrator_init, integrator_reserve`.
- Important structures or typed globals include `amba_pl010_data`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `integrator_init_early, integrator_init, integrator_reserve` or using `none in this file`.

## Dependencies
- Direct header dependencies include `linux/reboot.h, linux/amba/serial.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-versatile/integrator.c, sources/linux/arch/arm/mach-versatile/integrator_ap.c, sources/linux/arch/arm/mach-versatile/integrator_cp.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `integrator_init_early, integrator_init, integrator_reserve` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
