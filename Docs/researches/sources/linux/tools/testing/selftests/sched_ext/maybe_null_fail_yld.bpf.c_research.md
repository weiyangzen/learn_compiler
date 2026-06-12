# Research: sources/linux/tools/testing/selftests/sched_ext/maybe_null_fail_yld.bpf.c

## Purpose
Negative BPF verifier fixture that unsafely handles a possibly-null task pointer in yield context.

## Important APIs/Data Structures
Defines `maybe_null_running`, `maybe_null_fail_yield`, and struct_ops `maybe_null_fail`.

## Control Flow
The yield callback intentionally violates nullable pointer expectations so the verifier rejects the program during load.

## Dependencies
Depends on sched_ext yield callback annotations and verifier nullability enforcement.

## Integration Points
Consumed by `maybe_null.c` as one of the expected-failing skeletons.

## Risks
Verifier or callback contract changes can flip the expected result.

## Test/Build Signals
Expected signal is skeleton load failure.
