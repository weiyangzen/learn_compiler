# Research: sources/linux/arch/mips/include/asm/mach-cobalt/cobalt.h

## Purpose
Declares machine-specific service entry points without implementing them here. The header defines the public contract for platform timer, reset, or firmware helpers supplied elsewhere in the architecture code.

## Important APIs/Data Structures
Declared or inline entry points: `cobalt_machine_halt()`, `cobalt_machine_restart()`.
Representative macros/constants: `__ASM_COBALT_H`, `COBALT_BRD_ID_QUBE1`, `COBALT_BRD_ID_RAQ1`, `COBALT_BRD_ID_QUBE2`, `COBALT_BRD_ID_RAQ2`.

## Control Flow
The runtime control flow lives in implementation files; this header documents the callable entry points and expected sequencing between registration, configuration, enablement, and teardown operations.
Board-detection code sets `cobalt_board_id`, after which restart and halt paths branch on that identity or on the common Cobalt machine operations.

## Dependencies
Depends on matching implementations in platform source files and on any included type definitions used in the function signatures.

## Integration Points
Integration points are board setup code, platform devices, or drivers that invoke these services during initialization and shutdown.

## Risks
Prototype drift between declaration and implementation can cause subtle ABI or calling-convention bugs. Call ordering also matters when APIs represent stateful platform services such as timers or reset lines.

## Test/Build Signals
Build signal is clean linkage against the corresponding object files. Runtime signals come from the platform service behaving correctly when exercised by init code or drivers.
