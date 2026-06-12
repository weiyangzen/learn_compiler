# Research: sources/linux/tools/testing/selftests/powerpc/pmu/Makefile

## Purpose
Builds the base PowerPC PMU selftests and delegates to PMU subdirectories for EBB, sampling, and event-code tests.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS` for `count_instructions`, `count_stcx_fail`, `l3_bank_test`, and `per_event_excludes`; `EXTRA_SOURCES` for harness/event/lib/utils; `SUB_DIRS`; and specialized dependencies/flags for branch-loop and stcx helpers.

## Control Flow
The makefile includes shared kselftest infrastructure, builds base PMU binaries with common event/lib support, then recurses into subdirectories listed in `SUB_DIRS`.

## Dependencies
Depends on `event.c`, `lib.c`, `../utils.c`, `../harness.c`, `branch_loops.S`, `loop.S`, and PowerPC perf-event headers/support.

## Integration Points
Top-level build manifest for PMU tests; EBB tests under `pmu/ebb` are one of the delegated suites.

## Risks
PMU event encodings are CPU-specific. Build dependencies must match helper assembly needs, and runtime tests require perf permissions and supported counters.

## Test/Build Signals
Successful PMU build creates base binaries and enters subdirectories. Runtime pass means perf counters report values within expected ranges for the tested events.
