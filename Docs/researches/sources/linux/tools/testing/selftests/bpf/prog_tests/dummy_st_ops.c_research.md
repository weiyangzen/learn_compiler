# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/dummy_st_ops.c

## Purpose
Tests dummy struct_ops program loading, expected attach rejection, return-value behavior, tracing, and verifier failure cases.

## Important APIs/data structures
Uses `dummy_st_ops_success`, `dummy_st_ops_fail`, and `trace_dummy_st_ops` skeletons. Local `struct bpf_dummy_ops_state` mirrors kernel dummy ops state. Uses `bpf_map__attach_struct_ops` and `bpf_prog_test_run_opts`.

## Control flow
Subtests load success skeletons, verify attach returns `-EOPNOTSUPP`, run dummy init programs with test-run context, and exercise tracing around dummy operations. Failure skeleton tests validate verifier rejection of bad struct_ops programs.

## Dependencies
Requires struct_ops support, dummy ops kernel hooks, generated skeletons, and test-run support for target programs.

## Integration points
Connects struct_ops maps/programs with libbpf attach APIs and kernel dummy operation test hooks.

## Risks
Kernel support for dummy struct_ops may vary by config.

## Test/build signals
Success includes expected unsupported attach error, expected return values, trace counters, and expected failures for bad programs.
