# Research: sources/linux/arch/arm/mach-tegra/sleep-tegra20.S

## Purpose
- Contains Tegra20-specific assembly for hotplug, CPU teardown, and LP1 reset handling.
- It packages the assembly-only entry points `tegra20_hotplug_shutdown, tegra20_cpu_shutdown, tegra20_sleep_core_finish, tegra20_tear_down_cpu, tegra20_lp1_reset` that C code cannot safely replace during reset, suspend, or secondary CPU startup.

## Important APIs/Data Structures
- Assembly entry points exported here are `tegra20_hotplug_shutdown, tegra20_cpu_shutdown, tegra20_sleep_core_finish, tegra20_tear_down_cpu, tegra20_lp1_reset`.
- Important constants/macros include `EMC_CFG, EMC_ADR_CFG, EMC_NOP, EMC_SELF_REF, EMC_REQ_CTRL, EMC_EMC_STATUS, CLK_RESET_CCLK_BURST, CLK_RESET_CCLK_DIVIDER, and 15 more`.

## Control Flow
- The assembly path enters through `tegra20_hotplug_shutdown`, then branches or returns into `tegra20_hotplug_shutdown, tegra20_cpu_shutdown, tegra20_sleep_core_finish, tegra20_tear_down_cpu, and 1 more` depending on whether the CPU is booting, resuming, or parking.
- Because these routines run before normal C context is available, they manipulate CPU state, branch targets, and cache/MMU state directly.

## Dependencies
- Direct header dependencies include `linux/linkage.h, soc/tegra/flowctrl.h, asm/assembler.h, asm/proc-fns.h, asm/cp15.h, asm/cache.h, irammap.h, reset.h, and 1 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `irammap.h, reset.h, sleep.h`.

## Integration Points
- It also shares state or declarations with sibling files through `irammap.h, reset.h, sleep.h`.

## Risks
- The code runs in the most fragile boot or suspend windows, so any mistake in register sequencing, cache maintenance, or branch targets usually fails as a hard hang rather than a recoverable error.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
