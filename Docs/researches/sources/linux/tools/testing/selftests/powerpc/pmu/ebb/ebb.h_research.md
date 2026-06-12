# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/ebb.h

## Purpose
Declares the shared EBB PMU test API and state structure used by EBB test programs and support code.

## Important APIs/Data Structures
Defines `struct ebb_state` with PMC counts, EBB counters, enable flags, and trace buffer; constants `PMC_INDEX`, `NUM_PMC_VALUES`, and `COUNTER_OVERFLOW`; inline helpers `pmc_sample_period()` and `ebb_enable_pmc_counting()`; and prototypes for EBB setup, event, PMC, child, and support-detection functions.

## Control Flow
Individual tests include `ebb.h`, configure `ebb_state`/events, call setup/enable helpers, run workloads, and inspect shared counters through the declared functions.

## Dependencies
Includes PMU `event.h`, `lib.h`, EBB `trace.h`, and `reg.h` for event descriptors, pipes, tracing, and register access.

## Integration Points
Header-level contract between EBB tests, `ebb.c`, and `ebb_handler.S`.

## Risks
Global mutable `ebb_state` requires tests to clear/reset it between scenarios. PMC indexing assumes 1-based PMC numbers from callers.

## Test/Build Signals
Compile success across EBB tests and coherent handler/counter accounting at runtime show the API remains aligned with implementation.
