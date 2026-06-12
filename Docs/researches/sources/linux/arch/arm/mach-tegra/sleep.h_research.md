# Research: sources/linux/arch/arm/mach-tegra/sleep.h

## Purpose
- Defines low-power path constants and assembly-facing macros.
- It is declarative rather than imperative: the file defines interfaces and constants that sibling implementation files rely on.

## Important APIs/Data Structures
- Key C-visible routines are `tegra_resume, tegra_sleep_cpu_finish, tegra_disable_clean_inv_dcache, tegra20_hotplug_shutdown, tegra30_hotplug_shutdown, tegra20_tear_down_cpu, tegra30_tear_down_cpu`.
- Important constants/macros include `__MACH_TEGRA_SLEEP_H, TEGRA_ARM_PERIF_VIRT, TEGRA_FLOW_CTRL_VIRT, TEGRA_CLK_RESET_VIRT, TEGRA_APB_MISC_VIRT, TEGRA_PMC_VIRT, TEGRA_IRAM_RESET_BASE_VIRT, PMC_SCRATCH37, and 9 more`.

## Control Flow
- Headers do not execute directly; their control effect is through preprocessor guards and through the declarations they make available to including translation units.
- Consumers typically include this header before calling `tegra_resume, tegra_sleep_cpu_finish, tegra_disable_clean_inv_dcache, tegra20_hotplug_shutdown, tegra30_hotplug_shutdown, and 2 more` or using `__MACH_TEGRA_SLEEP_H, TEGRA_ARM_PERIF_VIRT, TEGRA_FLOW_CTRL_VIRT, TEGRA_CLK_RESET_VIRT, TEGRA_APB_MISC_VIRT, and 12 more`.

## Dependencies
- Direct header dependencies include `iomap.h, irammap.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `iomap.h, irammap.h`.

## Integration Points
- Within the scoped file set, sibling users include `sources/linux/arch/arm/mach-tegra/hotplug.c, sources/linux/arch/arm/mach-tegra/pm.c, sources/linux/arch/arm/mach-tegra/reset-handler.S, sources/linux/arch/arm/mach-tegra/reset.c, and 4 more`, which means this header is part of the shared contract inside this machine directory.
- It integrates by exporting `tegra_resume, tegra_sleep_cpu_finish, tegra_disable_clean_inv_dcache, tegra20_hotplug_shutdown, tegra30_hotplug_shutdown, tegra20_tear_down_cpu, and 1 more` to the sibling C or assembly files.

## Risks
- These declarations are a shared ABI inside the directory, so changing a macro layout or prototype signature can desynchronize multiple C and assembly files at once.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
