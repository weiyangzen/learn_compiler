# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_kptr_return.c

## Purpose
This compact selftest runs positive and negative skeleton suites for struct_ops callbacks that return kernel pointers.

## Important APIs/data structures
It uses `RUN_TESTS()` for `struct_ops_kptr_return` and four expected-failure variants: wrong type, invalid scalar, nonzero offset, and local kptr.

## Control flow
`test_struct_ops_kptr_return()` simply delegates all behavior to the generated skeleton test wrappers. The underlying skeleton tests perform load/attach or expected verifier rejection according to their section annotations.

## Dependencies
Dependencies include `test_progs.h`, all five generated skeleton headers, and verifier support for struct_ops kptr return checking.

## Integration points
This file is the host-side registration point that connects individual BPF object suites into the selftest runner.

## Risks
Because all detail is in generated skeleton/BPF program metadata, host-side diagnostics are limited to the `RUN_TESTS` output. Adding a new failure mode requires adding another skeleton include and call.

## Test/build signals
Build success proves all skeletons are generated. Runtime pass is reported by each `RUN_TESTS` suite according to its embedded expected load outcomes.
