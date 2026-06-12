# Research: sources/linux/tools/testing/selftests/powerpc/pmu/lib.h

## Purpose
Declares the PMU helper API and small data structures used by EBB and PMU tests for pipes, child control, and address ranges.

## Important APIs/Data Structures
- Data structures/types referenced or defined: `struct addr_range`.

## Control Flow
Runtime follows the local selftest pattern: initialize events or helpers, run a focused workload, gather counts/state, and assert expected PMU behavior.

## Dependencies
- Direct includes: `<stdbool.h>`, `<stdio.h>`, `<stdint.h>`, `<string.h>`, `<unistd.h>`.

## Integration Points
- Integrates with PMU process helpers for child synchronization, CPU binding/load generation, address ranges, and perf_event_paranoid checks.

## Risks
- Process tests are sensitive to synchronization errors and must clean up children on early failure paths.

## Test/Build Signals
- Header build signal is successful inclusion by its companion C/assembly tests without duplicate definitions or missing macros.
