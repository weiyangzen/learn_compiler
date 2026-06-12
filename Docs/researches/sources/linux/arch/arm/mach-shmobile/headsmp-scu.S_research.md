# Research: sources/linux/arch/arm/mach-shmobile/headsmp-scu.S

## Purpose
This assembly file provides the shared secondary CPU entry path for mach-shmobile systems that use an SCU-based cluster. Its job is to switch the local SCU power-status state to run mode before entering the generic secondary startup code.

## Important APIs/Data Structures
The exported entry point is `shmobile_boot_scu`. It consumes `r0` as the SCU base address, reads the CPU ID from `MPIDR`, and updates the SCU Power Status Register at offset `#8`.

## Control Flow
The flow is straightforward: derive local CPU ID, compute the corresponding 2-bit field in the SCU power-state register, clear it to indicate run mode, write back the updated word, and branch to `secondary_startup`. There is no looping or fallback path.

## Dependencies
It depends on `platsmp-scu.c` registering the hook with the correct SCU base physical address via `shmobile_smp_hook()`. It also depends on ARM SCU register layout matching the code's assumptions.

## Integration Points
This is the assembly entry used by `smp-emev2.c`, `smp-r8a7779.c`, and `smp-sh73a0.c` indirectly through `platsmp-scu.c`. It is the low-level bridge between a per-SoC wakeup mechanism and the generic ARM secondary startup flow.

## Risks
The file assumes a specific SCU power-status encoding and uses a raw writeback sequence with no additional validation. If a platform's SCU behavior diverges, secondary CPUs may never fully join coherency despite reaching the generic startup path.

## Test/Build Signals
Build signals include successful assembly and symbol linkage. Runtime confirmation is successful SCU-based secondary boot across the SoCs that route secondaries here.
