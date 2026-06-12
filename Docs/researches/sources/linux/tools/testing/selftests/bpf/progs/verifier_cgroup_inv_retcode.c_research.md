# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_cgroup_inv_retcode.c

## Purpose
This verifier test checks return-code validation for cgroup socket programs. It ensures cgroup hooks only return values in the allowed range.

## Important APIs and Data Structures
Seven `cgroup/sock` programs are named `with_invalid_return_code_test1` through `_test7`. Annotations expect failures for unknown or out-of-range values and success for accepted return handling. Expected messages require return values in `[0, 1]`.

## Control Flow
Each program constructs a return value through constants, unknown scalars, context-derived values, or branches, then exits. The verifier validates whether `R0` is known and within range.

## Dependencies
The source depends on cgroup socket program type semantics and verifier return-code checks.

## Integration Points
The verifier runner loads each annotated section and compares the result with the embedded expected messages.

## Risks
Return-code policy is program-type-specific. If cgroup socket semantics change, these expectations must change with them.

## Test/Build Signals
Expected signals are verifier rejection for out-of-range or unknown returns and success for the annotated valid case.
