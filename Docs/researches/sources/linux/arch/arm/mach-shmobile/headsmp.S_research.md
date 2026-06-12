# Research: sources/linux/arch/arm/mach-shmobile/headsmp.S

## Purpose
This assembly unit contains the shared Renesas secondary CPU reset vectors and a tiny per-CPU function dispatcher used after secondaries start. It supports both the generic and Gen2 reset-vector formats and provides a sleep loop for offline CPUs.

## Important APIs/Data Structures
Important symbols are `shmobile_boot_vector`, `shmobile_boot_vector_gen2`, `shmobile_boot_fn`, `shmobile_boot_fn_gen2`, `shmobile_boot_cpu_gen2`, `shmobile_smp_boot`, `shmobile_smp_sleep`, and the BSS arrays `shmobile_smp_mpidr`, `shmobile_smp_fn`, and `shmobile_smp_arg`. These globals are the shared data plane used by `platsmp.c` and SoC-specific SMP code.

## Control Flow
The first-stage reset vectors perform a long jump to the installed physical boot function; the Gen2 version has extra logic to bounce back to Boot ROM when watchdog-overflow and MMU state indicate that path is required. `shmobile_smp_boot` then matches the current MPIDR against the per-CPU arrays, dispatches the registered function with its argument when found, or falls back to `shmobile_smp_sleep`, which loops on `wfi`.

## Dependencies
It depends on the ARM core symbol `secondary_startup`, on `platsmp.c` and SoC-specific bring-up code to populate the BSS arrays, and on several fixed system register addresses used by the Gen2 watchdog/boot-ROM logic. The assembly also depends on `NR_CPUS`.

## Integration Points
This file is central to the Renesas SMP design in the subset. `platsmp.c` writes the dispatch tables, `pm-rcar-gen2.c` copies one of the reset vectors into SRAM, and SoC-specific setup files rely on these symbols being wired into boot-area registers.

## Risks
The global array protocol is compact but fragile; incorrect cache flushing or MPIDR mapping can strand secondaries in the sleep loop. The Gen2 watchdog/boot-ROM decision path is another sharp edge because it mixes bootloader expectations with kernel-installed vectors.

## Test/Build Signals
Build signals include successful assembly and cross-file linkage of all exported globals. Runtime signals are working secondary boot, correct CPU-specific dispatch, proper offline CPU sleep behavior, and correct Gen2 reset-vector handling after watchdog events.
