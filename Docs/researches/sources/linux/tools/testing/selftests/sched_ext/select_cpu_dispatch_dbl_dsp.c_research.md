# Research: sources/linux/tools/testing/selftests/sched_ext/select_cpu_dispatch_dbl_dsp.c

## Purpose
Harness for double-dispatch failure from `ops.select_cpu()`.

## Important APIs/Data Structures
Uses generated `select_cpu_dispatch_dbl_dsp` skeleton, struct_ops attach, UEI assertions, and `struct scx_test`.

## Control Flow
Setup opens and loads the skeleton. Run attaches the scheduler, sleeps one second, asserts UEI kind `SCX_EXIT_ERROR`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and sched_ext error reporting.

## Integration Points
Registered as `select_cpu_dispatch_dbl_dsp` in the runner.

## Risks
Fixed sleep assumes prompt execution of the bad callback.

## Test/Build Signals
Pass is observed error exit.
