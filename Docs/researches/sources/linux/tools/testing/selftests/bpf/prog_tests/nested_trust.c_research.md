# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/nested_trust.c

## Purpose
Runs nested trust verifier tests and optional nested acquire tests. It is a compact dispatcher for companion BPF skeletons that encode the actual cases.

## Important APIs/data structures
Uses `nested_trust_success.skel.h`, `nested_trust_failure.skel.h`, and `nested_acquire.skel.h` through `RUN_TESTS`.

## Control flow
`test_nested_trust()` always runs success and failure skeleton test sets. It runs `nested_acquire` only when `env.has_testmod` is true.

## Dependencies
Depends on the generated skeletons and optionally `bpf_testmod` for nested acquire coverage.

## Integration points
Provides the host entry point for verifier tests around nested trusted pointers/acquire semantics.

## Risks
Most detail is in the BPF objects. Optional coverage is skipped without the test module, so environments without `bpf_testmod` do not exercise all paths.

## Test/build signals
A pass is successful completion of `RUN_TESTS` for success/failure skeletons and, when available, the nested acquire skeleton.
