# Research: sources/linux/arch/arm/mach-footbridge/include/mach/uncompress.h

## Purpose
This header provides machine-local declarations, register constants, and compile-time contracts for neighboring `mach` sources.

## Important APIs/Data Structures
Primary routines: `putc`, `flush`.
Notable constants/macros: `DC21285_BASE`, `SER0_BASE`, `arch_decomp_setup`.

## Control Flow
Execution centers on routines such as `putc`, `flush`. Ordering is driven by generic ARM init callbacks, board init, or subsystem registration rather than by a standalone loop.

## Dependencies
Direct code dependencies: `asm/mach-types.h`.
The file also depends on generic ARM machine infrastructure and sibling `mach` sources that provide the helpers or declarations referenced by its local includes.

## Integration Points
Call-level integration surfaces include `putc`, `flush` when those symbols are referenced from other files or callback tables.

## Risks
- Header drift is risky because register definitions and prototypes are shared contracts; one stale macro can break multiple translation units.

## Test/Build Signals
Build signal: correctness is inferred indirectly from successful compilation of includers and runtime behavior of the constants/prototypes defined here.
No standalone unit tests are defined in this file; the closest signals are architecture build success and hardware boot/runtime behavior on the affected SoCs or boards.
