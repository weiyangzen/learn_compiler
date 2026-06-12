# Research: sources/linux/tools/testing/selftests/bpf/test_kmods/bpf_test_no_cfi.c

## Purpose
This kernel module registers a BPF struct_ops type without CFI stubs to exercise verifier and registration handling for a no-CFI-stub case.

## Important APIs/Data Structures
`struct bpf_test_no_cfi_ops` contains function pointers used as struct_ops callbacks. The file defines dummy `init`, `init_member`, `reg`, and `unreg` callbacks, two stub callback functions, a `struct bpf_struct_ops test_no_cif_ops`, and module init/exit hooks.

## Control Flow
On module load, `bpf_test_no_cfi_init()` registers the struct_ops type. The register callback may invoke provided operation callbacks. On unload, normal module exit runs; no complex state is retained.

## Dependencies
It includes Linux BPF, BTF, init, and module headers. It depends on kernel struct_ops registration support.

## Integration Points
The module contributes a negative or edge-case provider to BPF struct_ops selftests. It lets user-space tests verify behavior when the struct_ops definition lacks the usual CFI stub table.

## Risks
The filename and symbols intentionally test a narrow behavior; changing registration fields could make it no longer exercise the no-CFI path. Kernel configurations with stricter CFI requirements may expose different failure modes.

## Test/Build Signals
Build success confirms the struct_ops definition compiles. Runtime success is successful registration on module load, or the expected failure mode in tests that intentionally probe no-CFI handling.
