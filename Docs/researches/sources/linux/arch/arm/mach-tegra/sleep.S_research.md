# Research: sources/linux/arch/arm/mach-tegra/sleep.S

## Purpose
- Provides shared Tegra assembly helpers for cache maintenance, MMU shutdown, PLLP switching, and CPU sleep finalization.
- It packages the assembly-only entry points `tegra_disable_clean_inv_dcache, tegra_init_l2_for_a15, tegra_sleep_cpu_finish, tegra_shut_off_mmu, tegra_switch_cpu_to_pllp` that C code cannot safely replace during reset, suspend, or secondary CPU startup.

## Important APIs/Data Structures
- Assembly entry points exported here are `tegra_disable_clean_inv_dcache, tegra_init_l2_for_a15, tegra_sleep_cpu_finish, tegra_shut_off_mmu, tegra_switch_cpu_to_pllp`.
- Important constants/macros include `CLK_RESET_CCLK_BURST, CLK_RESET_CCLK_DIVIDER`.

## Control Flow
- The assembly path enters through `tegra_disable_clean_inv_dcache`, then branches or returns into `tegra_disable_clean_inv_dcache, tegra_init_l2_for_a15, tegra_sleep_cpu_finish, tegra_shut_off_mmu, and 1 more` depending on whether the CPU is booting, resuming, or parking.
- Because these routines run before normal C context is available, they manipulate CPU state, branch targets, and cache/MMU state directly.

## Dependencies
- Direct header dependencies include `linux/linkage.h, asm/assembler.h, asm/cache.h, asm/cp15.h, asm/hardware/cache-l2x0.h, iomap.h, sleep.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `iomap.h, sleep.h`.

## Integration Points
- It also shares state or declarations with sibling files through `iomap.h, sleep.h`.

## Risks
- The code runs in the most fragile boot or suspend windows, so any mistake in register sequencing, cache maintenance, or branch targets usually fails as a hard hang rather than a recoverable error.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
