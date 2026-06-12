# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockopt.c

## Purpose
This is a table-driven cgroup sockopt selftest for verifier and runtime behavior of `BPF_CGROUP_GETSOCKOPT` and `BPF_CGROUP_SETSOCKOPT`. It covers attach-type validation, context field permissions, optval bounds, optlen rewriting, errno propagation, syscall execution, and selected io_uring sockopt operations.

## Important APIs/data structures
The central data structure is `struct sockopt_test`, which stores a description, raw BPF instruction array, program/attach types, set/get sockopt inputs and expected outputs, expected error class, and io_uring support. `enum sockopt_test_error` classifies expected load, attach, setsockopt, and getsockopt failures. The file uses `bpf_prog_load`, `bpf_prog_attach`, `bpf_link_create`, `setsockopt`, `getsockopt`, `io_uring_prep_cmd`, and cgroup helpers.

## Control flow
`test_sockopt()` joins a cgroup and iterates over every table entry. `run_test()` loads the raw BPF program with the expected attach type, attaches either by legacy cgroup attach or `bpf_link`, creates an IPv4 stream socket, optionally runs setsockopt, optionally runs getsockopt, and compares returned optlen/optval or expected errno. io_uring variants run only for cases marked `io_uring_support`.

## Dependencies
Dependencies include `test_progs.h`, `cgroup_helpers.h`, mini liburing, Linux BPF instruction macros, cgroup sockopt support, and the availability of IP/TCP socket options used by the table.

## Integration points
The test is a direct libbpf syscall-level harness rather than a generated skeleton. It integrates with the BPF verifier through raw instruction arrays and with cgroup hook infrastructure through both `bpf_prog_attach` and `bpf_link_create`.

## Risks
The table mutates `set_optlen` and `get_optlen` for page-size adjustment, so repeated execution of the same process relies on stable behavior. io_uring result conventions differ from syscall `errno` conventions and are normalized in wrapper helpers. Kernel verifier message or sockopt semantics changes can shift expected outcomes.

## Test/build signals
Passing signals include expected load/attach denial for invalid programs, expected `EPERM`/`EFAULT`/`EOPNOTSUPP`, matching optlen and optval on success, and success for both attach APIs. Build requires mini liburing headers and cgroup sockopt definitions.
