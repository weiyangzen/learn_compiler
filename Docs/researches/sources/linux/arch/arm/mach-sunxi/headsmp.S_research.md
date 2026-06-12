# Research: sources/linux/arch/arm/mach-sunxi/headsmp.S

## Purpose
- Provides the assembly trampoline or holding-pen entry point used by secondary CPUs during SMP bring-up.
- It packages the assembly-only entry points `sunxi_mc_smp_cluster_cache_enable, sunxi_mc_smp_secondary_startup, sunxi_mc_smp_resume` that C code cannot safely replace during reset, suspend, or secondary CPU startup.

## Important APIs/Data Structures
- Assembly entry points exported here are `sunxi_mc_smp_cluster_cache_enable, sunxi_mc_smp_secondary_startup, sunxi_mc_smp_resume`.

## Control Flow
- The assembly path enters through `sunxi_mc_smp_cluster_cache_enable`, then branches or returns into `sunxi_mc_smp_cluster_cache_enable, sunxi_mc_smp_secondary_startup, sunxi_mc_smp_resume` depending on whether the CPU is booting, resuming, or parking.
- Because these routines run before normal C context is available, they manipulate CPU state, branch targets, and cache/MMU state directly.

## Dependencies
- Direct header dependencies include `linux/linkage.h, asm/assembler.h, asm/cputype.h`, which tie this file to the ARM machine layer, OF helpers, and the platform subsystems it touches.

## Integration Points
- No direct evidence was extracted from the file for this section.

## Risks
- The code runs in the most fragile boot or suspend windows, so any mistake in register sequencing, cache maintenance, or branch targets usually fails as a hard hang rather than a recoverable error.

## Test/Build Signals
- The file does not embed a dedicated test harness; validation comes from successful compilation, boot on matching hardware, and whether its registered callbacks are exercised.
- A practical integration signal is whether the registered machine, SMP, suspend, or assembly entry hooks are linked and reached during board bring-up.
