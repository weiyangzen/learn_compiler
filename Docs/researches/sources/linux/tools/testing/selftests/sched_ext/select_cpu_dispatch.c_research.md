# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dispatch.c

## Purpose
Harness for testing valid direct dispatch from `ops.select_cpu()`.

## Important APIs/Data Structures
Uses generated `select_cpu_dispatch` skeleton, `NUM_CHILDREN`, fork/wait, struct_ops attach, and `struct scx_test`.

## Control Flow
Setup loads the skeleton. Run attaches the scheduler, forks many children, waits for clean exits, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, process creation, and sched_ext runner helpers.

## Integration Points
Registered as `select_cpu_dispatch` in the runner.

## Risks
Large child count can stress process limits on small systems. The test mainly detects scheduler errors rather than detailed placement.

## Test/Build Signals
Pass is all children exiting zero and scheduler attach surviving the workload.
