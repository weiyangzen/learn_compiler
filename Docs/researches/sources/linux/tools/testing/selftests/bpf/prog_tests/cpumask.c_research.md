# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/cpumask.c

## Purpose
Tests BPF cpumask kfunc success and failure programs.

## Important APIs/data structures
Uses `cpumask_success` and `cpumask_failure` skeletons. `cpumask_success_testcases` lists program names to autoload and run individually. `verify_success` controls per-program loading.

## Control flow
The test runs generated failure cases with `RUN_TESTS`, then iterates success program names. Each success subtest opens the success skeleton, enables only the target program as needed, loads it, attaches or runs it, and checks that loading succeeds.

## Dependencies
Requires kernel cpumask kfunc support, generated skeletons, and verifier support for referenced operations.

## Integration points
Connects cpumask kfunc verifier rules with the selftest skeleton framework.

## Risks
Kernel feature gating is important; unsupported kfuncs produce load failures.

## Test/build signals
Success is expected failure skeleton behavior plus successful load/run for every named success testcase.
