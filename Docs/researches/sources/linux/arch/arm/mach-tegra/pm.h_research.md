# Research: sources/linux/arch/arm/mach-tegra/pm.h

## Purpose
- Declares the shared power-management structures, hooks, and constants used by sibling platform files.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `tegra20_lp1_iram_hook, tegra20_sleep_core_init, tegra30_lp1_iram_hook, tegra30_sleep_core_init`.
- Important structures or typed globals include `tegra_lp1_iram`.
- Important constants/macros include `_MACH_TEGRA_PM_H_`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `tegra20_lp1_iram_hook, tegra20_sleep_core_init, tegra30_lp1_iram_hook, tegra30_sleep_core_init` or using `_MACH_TEGRA_PM_H_`.

## Dependencies
- No direct evidence was extracted from the file for this section.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-tegra/pm-tegra20.c, sources/linux/arch/arm/mach-tegra/pm-tegra30.c, sources/linux/arch/arm/mach-tegra/pm.c, sources/linux/arch/arm/mach-tegra/tegra.c`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `tegra20_lp1_iram_hook, tegra20_sleep_core_init, tegra30_lp1_iram_hook, tegra30_sleep_core_init` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
