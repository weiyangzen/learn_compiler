# Research: sources/linux/arch/arm/mach-versatile/platsmp.h

## Purpose
- Contains ARM machine support logic for `platsmp.h` within `sources/linux/arch/arm/mach-versatile`.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `versatile_secondary_startup, versatile_secondary_init, versatile_boot_secondary, versatile_immitation_cpu_die`.
- Important structures or typed globals include `task_struct`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `versatile_secondary_startup, versatile_secondary_init, versatile_boot_secondary, versatile_immitation_cpu_die` or using `none in this file`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-versatile/hotplug.c, sources/linux/arch/arm/mach-versatile/platsmp-realview.c, sources/linux/arch/arm/mach-versatile/platsmp-vexpress.c, sources/linux/arch/arm/mach-versatile/platsmp.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `versatile_secondary_startup, versatile_secondary_init, versatile_boot_secondary, versatile_immitation_cpu_die` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
