# Research: sources/linux/arch/arm/mach-shmobile/rcar-gen2.h

## Purpose
This header declares the shared R-Car Gen2 power-management/bootstrap initializer. It is a minimal interface file used by other mach-shmobile components.

## Important APIs/Data Structures
The only API is `void rcar_gen2_pm_init(void);`. That function encapsulates SRAM reset-vector installation and reset-controller programming for Gen2 systems.

## Control Flow
There is no control flow in the header itself. Consumers decide when to invoke the initializer during their SMP setup sequence.

## Dependencies
It depends on `pm-rcar-gen2.c` to provide the implementation. The header intentionally keeps the dependency surface small.

## Integration Points
`platsmp-apmu.c` is the direct integration point in this subset, calling `rcar_gen2_pm_init()` during CPU preparation. That keeps APMU power-control logic separate from reset-vector installation logic.

## Risks
The risk is mostly stale declarations or overuse from the wrong context. Because the function has side effects on reset-controller state, callers need to invoke it only in the intended boot-preparation path.

## Test/Build Signals
Link success between `platsmp-apmu.c` and `pm-rcar-gen2.c` is the build signal. Runtime confirmation is that secondaries on Gen2 parts can actually boot after preparation.
