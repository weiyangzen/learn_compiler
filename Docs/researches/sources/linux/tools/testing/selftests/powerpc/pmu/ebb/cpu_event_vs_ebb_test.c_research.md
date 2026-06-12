# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_vs_ebb_test.c

## Purpose
Tests interaction between a regular CPU-wide perf event and an EBB event.

## Important APIs/Data Structures
Defines `setup_cpu_event()`, `cpu_event_vs_ebb()`, and `main()` with shared EBB/perf helper usage.

## Control Flow
The test opens a CPU event, attempts EBB event setup in the same resource context, runs or forks workload as needed, and checks that coexistence or rejection matches expectations.

## Dependencies
Uses signal/process/wait/unistd headers and `ebb.h`.

## Integration Points
Complements the pinned variant by covering ordinary CPU-event scheduling against EBB events.

## Risks
PMU resource availability and perf permissions can change expected behavior. Tests must distinguish unsupported EBB from incorrect coexistence behavior.

## Test/Build Signals
Runtime pass means CPU perf events and EBB setup interacted according to the expected kernel PMU policy.
