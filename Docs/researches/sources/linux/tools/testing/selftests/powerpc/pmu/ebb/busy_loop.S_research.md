# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/busy_loop.S

## Purpose
Provides deterministic busy-loop assembly workloads for EBB PMU tests.

## Important APIs/Data Structures
Exports `core_busy_loop` and related local loop labels. The routine saves registers, initializes counters, performs repeated arithmetic/branch work, and restores state before returning.

## Control Flow
EBB tests call the loop after enabling PMU events. The loop consumes cycles/instructions until an EBB handler or counter condition causes test progress.

## Dependencies
Includes `<ppc-asm.h>` and relies on PowerPC ABI register save/restore conventions.

## Integration Points
Linked into EBB tests through the EBB Makefile as a shared workload generator.

## Risks
If the loop is optimized away it would lose value, so it is hand-written assembly. Register save/restore mistakes can corrupt the caller or EBB handler state.

## Test/Build Signals
Build success and EBB tests observing counter increments/handler delivery during `core_busy_loop` validate the workload.
