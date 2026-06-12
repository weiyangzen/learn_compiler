# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/clone_attach_btf_id.c

## Purpose
Checks that cloned or reopened tracing BPF programs preserve the attach BTF ID needed for fentry/fexit-style attachment metadata.

## Important APIs/data structures
Uses `clone_attach_btf_id` skeleton and `bpf_prog_get_info_by_fd` through helper `get_prog_attach_btf_id`. The central data is `struct bpf_prog_info.attach_btf_id`.

## Control flow
The test loads the skeleton, obtains program FDs for relevant generated programs, reads their program info, and compares attach BTF IDs across original and clone paths.

## Dependencies
Requires BTF-enabled kernel, tracing program support, and generated skeleton programs with attach targets.

## Integration points
Validates libbpf skeleton program loading against kernel program-info reporting.

## Risks
Kernel versions without attach-BTF reporting or mismatched target symbols can cause load or comparison failures.

## Test/build signals
Passing signal is successful skeleton load and matching nonzero attach BTF IDs where expected.
