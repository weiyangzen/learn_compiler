# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_willing_child_test.c

## Purpose
Tests EBB delivery for a child process that deliberately participates in the EBB setup/workload protocol.

## Important APIs/Data Structures
Defines `victim_child()`, `ebb_on_willing_child()`, and `main()` using pipes/process helpers from EBB support.

## Control Flow
Parent and child synchronize so the child is ready to run the workload under EBB conditions. The parent configures events, signals or coordinates start, then waits and checks child/EBB outcomes.

## Dependencies
Uses signal, fork/wait/unistd, stdbool/stdio/stdlib, and `ebb.h`.

## Integration Points
Complements `ebb_on_child_test.c` by reducing setup races and validating cooperative child task behavior under EBB.

## Risks
Pipe/signal synchronization errors can make failures look like PMU problems. EBB support and perf event permissions remain required.

## Test/Build Signals
Pass means a cooperative child can run under the intended EBB event setup and terminate with expected EBB state/results.
