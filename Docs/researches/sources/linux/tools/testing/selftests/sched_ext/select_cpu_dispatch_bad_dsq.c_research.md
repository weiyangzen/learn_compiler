# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dispatch_bad_dsq.c

## Purpose
Harness for verifying graceful failure on direct dispatch to an invalid DSQ.

## Important APIs/Data Structures
Uses generated `select_cpu_dispatch_bad_dsq` skeleton, struct_ops attach, one-second sleep, UEI assertion, and `struct scx_test`.

## Control Flow
Setup loads the skeleton. Run attaches the scheduler, sleeps, asserts UEI kind `SCX_EXIT_ERROR`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and kernel sched_ext error reporting.

## Integration Points
Registered as `select_cpu_dispatch_bad_dsq`.

## Risks
Asynchronous scheduler error timing may make the fixed sleep important.

## Test/Build Signals
Pass is `SCX_EXIT_ERROR`; clean or absent UEI exit fails.
