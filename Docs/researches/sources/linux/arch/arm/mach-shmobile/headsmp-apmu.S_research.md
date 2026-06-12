# Research: sources/linux/arch/arm/mach-shmobile/headsmp-apmu.S

## Purpose
This assembly stub is the secondary CPU entry point for Renesas systems that use APMU-based bring-up with Cortex-A7/A15 cores. It performs the minimum per-CPU secure timer offset setup before handing off to the generic ARM secondary startup path.

## Important APIs/Data Structures
The exported symbol is `shmobile_boot_apmu`. Its only operations are a branch-and-link to `secure_cntvoff_init` and a tail branch to the generic `secondary_startup`.

## Control Flow
Control flow is linear: newly released secondaries enter `shmobile_boot_apmu`, initialize CNTVOFF handling, and immediately continue into the common ARM secondary startup sequence. There is no local branching or state.

## Dependencies
It depends on `secure_cntvoff_init` being available and on `platsmp-apmu.c` registering this symbol as the per-CPU boot hook through `shmobile_smp_hook()`. It also relies on the generic ARM `secondary_startup` entry from the architecture core.

## Integration Points
The direct integration is with `platsmp-apmu.c`, which points waking CPUs at this entry when bringing up or resuming APMU-managed cores. It is one of the assembly pieces behind the declarations in `common.h`.

## Risks
The stub is tiny, so most risk is architectural: if timer virtualization state needs more setup on a given core revision, this handoff may be insufficient. Any mismatch with the expected privilege/security context would surface during secondary boot.

## Test/Build Signals
Build success means the symbol assembles and links against `secure_cntvoff_init` and `secondary_startup`. Runtime confirmation is successful APMU secondary CPU bring-up with correct architectural timer behavior.
