# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_maybe_null.c

## Purpose
This file verifies verifier handling of nullable struct_ops callback pointers: checked access should load, unchecked access should fail.

## Important APIs/data structures
It uses two skeletons: `struct_ops_maybe_null` for the accepted case and `struct_ops_maybe_null_fail` for the rejected case. There are no custom host data structures beyond skeleton pointers.

## Control flow
`test_struct_ops_maybe_null()` runs two subtests. `maybe_null()` opens and loads the positive skeleton and destroys it. `maybe_null_fail()` opens and loads the negative skeleton and asserts that open/load returns an error pointer; if it unexpectedly succeeds, it destroys the skeleton.

## Dependencies
Dependencies include generated skeleton headers and verifier support for nullable pointer tracking in struct_ops programs.

## Integration points
The file links BPF verifier semantic checks into the selftest runner without attaching programs, because verification happens at load time.

## Risks
The negative path depends on exact verifier rejection behavior. If verifier support changes to accept a once-invalid pattern, this host test must be updated along with the BPF program intent.

## Test/build signals
Pass requires the positive skeleton to load and the fail skeleton to be rejected at open/load time.
