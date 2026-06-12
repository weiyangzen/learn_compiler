# Research: sources/linux/arch/arm/mach-sti/smp.h

## Purpose
- Declares the SMP entry points and shared externs used by the board and SMP source files.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `sti_secondary_startup`.
- Important structures or typed globals include `smp_operations`.
- Important constants/macros include `__MACH_STI_SMP_H`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `sti_secondary_startup` or using `__MACH_STI_SMP_H`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-sti/board-dt.c, sources/linux/arch/arm/mach-sti/platsmp.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `sti_secondary_startup` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
