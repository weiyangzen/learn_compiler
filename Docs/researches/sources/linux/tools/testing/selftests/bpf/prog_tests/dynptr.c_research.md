# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/dynptr.c

## Purpose
Tests dynptr verifier and runtime behavior across success and failure programs, including skb, xdp, ringbuf, and invalid setup cases.

## Important APIs/data structures
Uses `dynptr_success` and `dynptr_fail` skeletons. `enum test_setup_type` chooses setup mode, and the table maps program names to setup requirements. Uses packet test-run helpers and constants such as `PAGE_SIZE_64K`.

## Control flow
Failure cases run through generated skeleton tests. Success cases open the success skeleton, enable a target program, perform any required packet/ringbuf setup, run or attach the program, and verify successful behavior.

## Dependencies
Requires dynptr helper support, generated skeletons, packet test-run support, and ringbuf/map features used by BPF code.

## Integration points
Exercises dynptr APIs from multiple BPF program contexts.

## Risks
Verifier expectations are kernel-version sensitive as dynptr rules evolve.

## Test/build signals
Success is expected verifier rejection for failure cases and clean load/run for each named success case.
