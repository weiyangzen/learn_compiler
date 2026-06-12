# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_no_cfi.c

## Purpose
This test loads a kernel module that attempts to register struct_ops types with and without CFI stubs, validating that missing CFI stub registration is rejected as expected by the module's own init logic.

## Important APIs/data structures
The host code uses `open("bpf_test_no_cfi.ko")`, `finit_module()`, and `delete_module()`. There are no BPF skeletons in this host file.

## Control flow
`test_struct_ops_no_cfi()` runs `load_bpf_test_no_cfi()`, which opens the module file, loads it, closes the fd, and then unloads the module. The module load succeeds only if the internal registration result matches expectations.

## Dependencies
Dependencies include `bpf_test_no_cfi.ko`, module loading permissions, `testing_helpers.h`, and kernel support for the struct_ops/CFI-stub checks exercised by the module.

## Integration points
This selftest integrates with kernel module loading rather than libbpf skeleton loading, using module init as the actual test harness.

## Risks
Requires privilege and a built module artifact in the working directory. Failure can come from module policy/signing/lockdown rather than the struct_ops behavior under test.

## Test/build signals
Pass requires the module fd to open, `finit_module()` to return zero, and `delete_module("bpf_test_no_cfi")` to return zero.
