# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/syscall.c

## Purpose
This file tests BPF programs of syscall flavor that create/load BPF resources and update map-in-map structures from inside BPF. It validates returned file descriptors, verifier log propagation, and map contents.

## Important APIs/data structures
The local `struct args` passes log buffer address/size, max entries, and output FDs for map, program, and BTF. The `syscall` skeleton provides programs `load_prog` and `update_outer_map`. The harness uses `bpf_prog_test_run_opts`, `bpf_map_lookup_elem`, and explicit FD cleanup.

## Control flow
`test_syscall_load_prog()` loads the skeleton, runs `load_prog` with context, expects retval 1, checks that map and program FDs were returned, checks verifier log content, and verifies key 12 maps to value 34 in the created map. `test_syscall_update_outer_map()` runs the second program and expects retval 1. `test_syscall()` dispatches both as subtests.

## Dependencies
Dependencies include syscall-program support in the kernel, generated `syscall` skeleton, BTF/map/program creation helpers in the companion BPF object, and libbpf test-run support for context input.

## Integration points
The file integrates BPF-invoked resource creation with user-space FD ownership and cleanup. It validates that resources created by a BPF program are usable from user space after test-run returns.

## Risks
FD leaks are possible if cleanup paths miss returned descriptors. The verifier log assertion checks the beginning of the buffer and depends on companion program behavior. Kernel support for syscall BPF programs is required.

## Test/build signals
Passing signals are `bpf_prog_test_run_opts()` returning 0, BPF retval 1, positive returned FDs, verifier log beginning with processed text, map lookup success, and value 34 at key 12.
