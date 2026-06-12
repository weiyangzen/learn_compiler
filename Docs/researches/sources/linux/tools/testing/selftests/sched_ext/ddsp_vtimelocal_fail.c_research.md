# Research: sources/linux/tools/testing/selftests/sched_ext/ddsp_vtimelocal_fail.c

## Purpose
User-space harness for validating that direct vtime dispatch to `SCX_DSQ_LOCAL` fails cleanly.

## Important APIs/Data Structures
Uses generated `ddsp_vtimelocal_fail` skeleton, `bpf_map__attach_struct_ops()`, UEI fields, and `SCX_EQ` assertions.

## Control Flow
Setup opens and loads the skeleton. Run attaches the scheduler, sleeps to let it execute, asserts UEI kind `SCX_EXIT_ERROR`, destroys the link, and returns pass. Cleanup destroys the skeleton.

## Dependencies
Depends on libbpf, generated skeleton, and sched_ext runner utilities.

## Integration Points
Registered as `ddsp_vtimelocal_fail` in the sched_ext runner.

## Risks
As a negative test, success depends on the kernel rejecting the exact invalid operation and recording UEI promptly.

## Test/Build Signals
Pass is an observed error exit; missing or clean UEI exit fails the test.
