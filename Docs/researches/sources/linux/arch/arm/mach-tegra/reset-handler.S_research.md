# Research: sources/linux/arch/arm/mach-tegra/reset-handler.S

## Purpose
- Implements the low-level Tegra resume and CPU reset handler that runs from IRAM after reset or low-power wakeup.
- It packages the assembly-only entry points `tegra_resume, tegra_resume_trusted_foundations, __tegra_cpu_reset_handler_start, __tegra_cpu_reset_handler, __tegra_cpu_reset_handler_end` that C code cannot safely replace during reset, suspend, or secondary CPU startup.

## Important APIs/Data Structures
- Assembly entry points exported here are `tegra_resume, tegra_resume_trusted_foundations, __tegra_cpu_reset_handler_start, __tegra_cpu_reset_handler, __tegra_cpu_reset_handler_end`.
- Important constants/macros include `PMC_SCRATCH41`.

## Control Flow
- The assembly path enters through `tegra_resume`, then branches or returns into `tegra_resume, tegra_resume_trusted_foundations, __tegra_cpu_reset_handler_start, __tegra_cpu_reset_handler, and 1 more` depending on whether the CPU is booting, resuming, or parking.
- Because these routines run before normal C context is available, they manipulate CPU state, branch targets, and cache/MMU state directly.

## Dependencies
- Direct header dependencies include `linux/init.h, linux/linkage.h, soc/tegra/flowctrl.h, soc/tegra/fuse.h, asm/assembler.h, asm/asm-offsets.h, asm/cache.h, iomap.h, and 2 more`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.
- Local cross-file dependencies are `iomap.h, reset.h, sleep.h`.

## Integration Points
- It also shares state or declarations with sibling files through `iomap.h, reset.h, sleep.h`.

## Risks
- The code runs in the most fragile boot or suspend windows, so any mistake in register sequencing, cache maintenance, or branch targets usually fails as a hard hang rather than a recoverable error.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
