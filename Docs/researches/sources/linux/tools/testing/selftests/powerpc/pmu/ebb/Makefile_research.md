# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/Makefile

## Purpose
Builds the PowerPC Event-Based Branching (EBB) PMU selftest suite and shared EBB support objects.

## Important APIs/Data Structures
Defines a large `TEST_GEN_PROGS` set for EBB behavior tests, `EXTRA_SOURCES` including `ebb.c`, `ebb_handler.S`, trace/event/lib utilities, and target dependencies such as `busy_loop.S`.

## Control Flow
The makefile includes build support, delegates parent no-arg builds, compiles each EBB test with shared PMU/EBB sources, and links assembly handlers/workloads into the relevant binaries.

## Dependencies
Depends on PMU parent support files, `trace.c`, `event.c`, `lib.c`, `ebb.c`, `ebb_handler.S`, and PowerPC register/PMU headers.

## Integration Points
Subdirectory of the PMU suite dedicated to EBB-specific kernel and hardware behavior.

## Risks
Many tests require EBB-capable hardware and permissive perf settings. Missing shared sources can break all EBB binaries because most tests include `ebb.h`.

## Test/Build Signals
Successful build creates the EBB binaries; runtime pass requires EBB support detection, event setup, handler invocation, and counter checks to succeed.
