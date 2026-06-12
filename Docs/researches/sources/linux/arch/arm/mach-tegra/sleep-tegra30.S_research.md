# Research: sources/linux/arch/arm/mach-tegra/sleep-tegra30.S

## Purpose
- Contains Tegra30-class assembly for hotplug, CPU teardown, secondary suspend, and LP1 reset handling.
- It packages the assembly-only entry points `tegra30_hotplug_shutdown, tegra30_cpu_shutdown, tegra30_sleep_core_finish, tegra30_pm_secondary_cpu_suspend, tegra30_tear_down_cpu, and 1 more` that C code cannot safely replace during reset, suspend, or secondary CPU startup.

## Important APIs/Data Structures
- Assembly entry points exported here are `tegra30_hotplug_shutdown, tegra30_cpu_shutdown, tegra30_sleep_core_finish, tegra30_pm_secondary_cpu_suspend, tegra30_tear_down_cpu, tegra30_lp1_reset`.
- Important constants/macros include `EMC_CFG, EMC_ADR_CFG, EMC_TIMING_CONTROL, EMC_NOP, EMC_SELF_REF, EMC_MRW, EMC_FBIO_CFG5, EMC_AUTO_CAL_CONFIG, and 45 more`.

## Control Flow
- The assembly path enters through `tegra30_hotplug_shutdown`, then branches or returns into `tegra30_hotplug_shutdown, tegra30_cpu_shutdown, tegra30_sleep_core_finish, tegra30_pm_secondary_cpu_suspend, and 2 more` depending on whether the CPU is booting, resuming, or parking.
- Because these routines run before normal C context is available, they manipulate CPU state, branch targets, and cache/MMU state directly.

## Dependencies
- Direct header dependencies include `linux/linkage.h, soc/tegra/flowctrl.h, soc/tegra/fuse.h, asm/asm-offsets.h, asm/assembler.h, asm/cache.h, irammap.h, sleep.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `irammap.h, sleep.h`.

## Integration Points
- It also shares state or declarations with sibling files through `irammap.h, sleep.h`.

## Risks
- The code runs in the most fragile boot or suspend windows, so any mistake in register sequencing, cache maintenance, or branch targets usually fails as a hard hang rather than a recoverable error.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
