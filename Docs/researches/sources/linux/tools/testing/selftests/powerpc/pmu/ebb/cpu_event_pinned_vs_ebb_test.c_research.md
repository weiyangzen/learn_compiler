# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/cpu_event_pinned_vs_ebb_test.c

## Purpose
Tests interaction between a pinned CPU-wide perf event and an EBB event, ensuring resource conflicts are handled correctly.

## Important APIs/Data Structures
Defines `setup_cpu_event()`, `cpu_event_pinned_vs_ebb()`, and `main()` using EBB and perf event helpers.

## Control Flow
The test creates a CPU event with pinned constraints, forks or coordinates workload execution, attempts to create/use an EBB event alongside it, and validates whether the kernel accepts or rejects the combination as expected.

## Dependencies
Uses signal/process/wait/unistd headers and `ebb.h` for event setup and EBB support routines.

## Integration Points
Part of the EBB PMU sub-suite focused on perf resource arbitration.

## Risks
Perf scheduling rules and available PMU counters vary by CPU and kernel configuration. Pinned events can fail for environmental reasons unrelated to EBB correctness.

## Test/Build Signals
Pass means the pinned CPU event and EBB interaction produced the expected open/enable behavior and child status.
