# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dfl.c

## Purpose
Harness for validating default select_cpu behavior when enqueue dispatch remains enabled.

## Important APIs/Data Structures
Uses generated `select_cpu_dfl` skeleton, forks child workloads, waits for them, checks BSS `saw_local`, and registers `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run attaches the scheduler, forks several children that immediately exit or run minimal work, waits for clean exits, asserts `saw_local` is false, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on fork/wait, libbpf, generated skeleton, and sched_ext runner helpers.

## Integration Points
Registered as `select_cpu_dfl` and paired with its BPF scheduler.

## Risks
Coverage is sensitive to whether child tasks trigger the default select/enqueue path and matching BPF name filters.

## Test/Build Signals
Pass is children exiting zero and `saw_local` false.
