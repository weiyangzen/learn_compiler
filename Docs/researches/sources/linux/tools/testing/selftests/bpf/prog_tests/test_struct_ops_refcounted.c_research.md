# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_refcounted.c

## Purpose
This file registers positive and negative generated tests for refcounted struct_ops behavior.

## Important APIs/data structures
It includes skeletons for the accepted case and three failure modes: reference leak, global subprogram, and tail call. All host execution is delegated through `RUN_TESTS()`.

## Control flow
`test_struct_ops_refcounted()` runs the accepted skeleton suite first, then the three expected-failure suites.

## Dependencies
Dependencies include `test_progs.h`, generated skeleton headers, and verifier/kernel support for refcounted struct_ops constraints.

## Integration points
This file is the selftest runner entry point for the corresponding BPF objects.

## Risks
Host code has no custom cleanup or diagnostics; semantic detail lives in the BPF objects and generated skeleton metadata. Expected-failure behavior can change with verifier semantics.

## Test/build signals
Build requires all four skeletons. Runtime pass is reported by the `RUN_TESTS` framework for each suite.
