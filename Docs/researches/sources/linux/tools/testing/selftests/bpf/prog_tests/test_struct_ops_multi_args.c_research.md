# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_multi_args.c

## Purpose
This file registers the generated `struct_ops_multi_args` test suite, which validates struct_ops callbacks with multiple arguments.

## Important APIs/data structures
There is no custom host-side state. The only important API is `RUN_TESTS(struct_ops_multi_args)`, which delegates to generated skeleton selftest machinery.

## Control flow
`test_struct_ops_multi_args()` invokes the skeleton suite. All program selection, load, attach, and verifier assertions are controlled by the generated skeleton and BPF object.

## Dependencies
Dependencies include `test_progs.h`, `struct_ops_multi_args.skel.h`, and kernel/verifier support for the struct_ops callback signatures encoded in the BPF object.

## Integration points
The file is the selftest runner entry point for the BPF object.

## Risks
Host-side observability is minimal; failures must be interpreted from skeleton suite output and verifier logs.

## Test/build signals
Build requires the skeleton header. Runtime pass is whatever `RUN_TESTS(struct_ops_multi_args)` reports.
