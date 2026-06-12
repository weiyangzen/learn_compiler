# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_child_test.c

## Purpose
Tests EBB behavior when an event is targeted at or inherited by a child process that is not explicitly cooperating beyond running workload code.

## Important APIs/Data Structures
Defines `victim_child()`, `ebb_on_child()`, and `main()` with shared EBB helpers and process synchronization.

## Control Flow
The parent forks a child, configures or observes EBB-capable events around the child workload, waits for completion, and verifies whether EBB delivery/state matches expected child-target behavior.

## Dependencies
Uses signal, fork/wait/unistd, stdbool/stdio/stdlib, and `ebb.h`.

## Integration Points
Part of EBB process-scope coverage, checking perf event targeting across forked tasks.

## Risks
Child scheduling and perf permissions influence event delivery. Parent/child synchronization must prevent racing event setup against child exit.

## Test/Build Signals
Pass means the child-target EBB scenario produced expected event behavior and child exit status.
