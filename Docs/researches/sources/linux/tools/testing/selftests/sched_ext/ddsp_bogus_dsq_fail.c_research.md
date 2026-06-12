# Research: sources/linux/tools/testing/selftests/sched_ext/ddsp_bogus_dsq_fail.c

## Purpose
Harness for the bogus direct-vtime-dispatch DSQ negative test.

## Important APIs/Data Structures
Uses generated `ddsp_bogus_dsq_fail` skeleton, struct_ops attach, UEI checks, and `struct scx_test` registration.

## Control Flow
Setup opens and loads the skeleton. Run attaches the scheduler, sleeps one second, asserts UEI kind is `SCX_EXIT_ERROR`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, `scx_test.h`, generated skeleton, and the kernel producing the expected sched_ext error on invalid DSQ dispatch.

## Integration Points
Registered as `ddsp_bogus_dsq_fail` in the sched_ext runner.

## Risks
The one-second delay assumes enough scheduling activity to hit the invalid path.

## Test/Build Signals
Pass is observing `SCX_EXIT_ERROR`; clean exit or no exit is a failure.
