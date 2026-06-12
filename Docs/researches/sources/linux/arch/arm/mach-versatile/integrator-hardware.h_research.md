# Research: sources/linux/arch/arm/mach-versatile/integrator-hardware.h

## Purpose
- Contains ARM machine support logic for `integrator-hardware.h` within `sources/linux/arch/arm/mach-versatile`.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Important constants/macros include `INTEGRATOR_HARDWARE_H, IO_BASE, IO_SIZE, IO_START, IO_ADDRESS(x), __io_address(n), INTEGRATOR_BOOT_ROM_LO, INTEGRATOR_BOOT_ROM_HI, and 210 more`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `none in this file` or using `INTEGRATOR_HARDWARE_H, IO_BASE, IO_SIZE, IO_START, IO_ADDRESS(x), and 213 more`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-versatile/integrator.c, sources/linux/arch/arm/mach-versatile/integrator_ap.c, sources/linux/arch/arm/mach-versatile/integrator_cp.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `INTEGRATOR_HARDWARE_H, IO_BASE, IO_SIZE, IO_START, IO_ADDRESS(x), __io_address(n), and 212 more` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
