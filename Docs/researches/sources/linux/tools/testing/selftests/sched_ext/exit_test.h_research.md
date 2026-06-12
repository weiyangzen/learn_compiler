# Research: sources/linux/tools/testing/selftests/sched_ext/exit_test.h

## Purpose
Defines the shared enumeration of scheduler callback sites used by the sched_ext exit selftest.

## Important APIs/Data Structures
The important data structure is `enum exit_test_case`, with values for init, select_cpu, enqueue, dispatch, enable, init_task, and a `NUM_EXITS` sentinel.

## Control Flow
There is no runtime control flow; it provides compile-time constants consumed by both BPF and userspace halves of the exit test.

## Dependencies
Depends only on C preprocessing and inclusion by `exit.bpf.c` and `exit.c`.

## Integration Points
This header is the contract that lets userspace iterate cases and BPF compare `exit_point` values.

## Risks
Adding or reordering enum values changes test coverage and expected UEI exit codes; both BPF and userspace must be rebuilt together.

## Test/Build Signals
Build signal is successful inclusion in both BPF and C compilation; runtime coverage appears through the `exit` runner test.
