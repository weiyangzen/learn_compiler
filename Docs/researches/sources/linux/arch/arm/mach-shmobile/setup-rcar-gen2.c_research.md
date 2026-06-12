# Research: sources/linux/arch/arm/mach-shmobile/setup-rcar-gen2.c

## Purpose
This file provides the DT machine descriptors and timer initialization policy for the R-Car Gen2 and RZ/G1 families. Its main job is to ensure the ARM architectural timer runs with the correct frequency and to integrate secure CNTVOFF handling when firmware has not already done so.

## Important APIs/Data Structures
Important functions are `get_extal_freq()` and `rcar_gen2_timer_init()`. Key data include the `cpg_matches[]` compatible table used to find the external oscillator clock and the two DT compatibility lists for R-Car Gen2 and RZ/G1 machine descriptors.

## Control Flow
Timer init first decides whether firmware/PSCI has likely already configured the architectural timer; if not, it resets CNTVOFF, derives the correct timer frequency either from SoC-specific constants or `EXTAL/2`, maps the armgcnt register block, updates `CNTFID0` and `CNTCR` only when needed, then runs `of_clk_init(NULL)` and `timer_probe()`. Two `DT_MACHINE_START` descriptors reuse this initializer for separate compatible families.

## Dependencies
It depends on DT clock descriptions, optional PSCI presence, secure CNTVOFF support, generic clocksource/timer probing, and hard-coded timer control register addresses. The file also assumes particular clocking rules for several named SoCs.

## Integration Points
This setup code integrates with the common Renesas late-init path and complements `platsmp-apmu.c` plus `pm-rcar-gen2.c` for multicore Gen2 systems. It is the timer-side counterpart to those SMP/bootstrap helpers.

## Risks
Timer-frequency mistakes are global and severe: they skew scheduling, delays, and timekeeping. The conditional assumption that PSCI-enabled firmware has already done the secure timer setup is also a policy risk if a bootloader violates that expectation.

## Test/Build Signals
Build signals include successful linkage against clocksource, OF clock, PSCI, and secure CNTVOFF support. Runtime validation means accurate clocksource frequency, sane delays, and no secure-access aborts while updating the counter module.
