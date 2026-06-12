# Research: sources/linux/arch/arm/mach-tegra/reset.h

## Purpose
- Declares reset-handler layout constants and exported helpers.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `__tegra_cpu_reset_handler_start, __tegra_cpu_reset_handler, __tegra20_cpu1_resettable_status_offset, __tegra_cpu_reset_handler_end`.
- Important constants/macros include `__MACH_TEGRA_RESET_H, TEGRA_RESET_MASK_PRESENT, TEGRA_RESET_MASK_LP1, TEGRA_RESET_MASK_LP2, TEGRA_RESET_STARTUP_SECONDARY, TEGRA_RESET_STARTUP_LP2, TEGRA_RESET_STARTUP_LP1, TEGRA_RESET_TF_PRESENT, and 6 more`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `__tegra_cpu_reset_handler_start, __tegra_cpu_reset_handler, __tegra20_cpu1_resettable_status_offset, __tegra_cpu_reset_handler_end` or using `__MACH_TEGRA_RESET_H, TEGRA_RESET_MASK_PRESENT, TEGRA_RESET_MASK_LP1, TEGRA_RESET_MASK_LP2, TEGRA_RESET_STARTUP_SECONDARY, and 9 more`.

## Dependencies
- Direct header dependencies include `irammap.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `irammap.h`.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-tegra/platsmp.c, sources/linux/arch/arm/mach-tegra/pm.c, sources/linux/arch/arm/mach-tegra/reset-handler.S, sources/linux/arch/arm/mach-tegra/reset.c, and 2 more`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `__tegra_cpu_reset_handler_start, __tegra_cpu_reset_handler, __tegra20_cpu1_resettable_status_offset, __tegra_cpu_reset_handler_end` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
