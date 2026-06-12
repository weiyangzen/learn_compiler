# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockopt_multi.c

## Purpose
This file tests cgroup sockopt hook ordering across a parent and child cgroup. It verifies that getsockopt and setsockopt programs in nested cgroups compose in the expected order and that errors propagate when a program sees an unexpected value.

## Important APIs/data structures
The key generated object is `sockopt_multi`, with `_getsockopt_parent`, `_getsockopt_child`, and `_setsockopt` programs. The harness uses `bpf_program__attach_cgroup`, `bpf_link__destroy`, `setsockopt`, `getsockopt`, and `test__join_cgroup()` for `/parent` and `/parent/child`.

## Control flow
`test_sockopt_multi()` joins parent and child cgroups, loads the skeleton, stores page size in BSS, creates an IPv4 stream socket, and runs two helper tests. `run_getsockopt_test()` first verifies plain kernel `IP_TOS`, then attaches the child getsockopt program to rewrite `0x80` to `0x90`, then attaches the parent to rewrite `0x90` to `0xA0`, and finally validates EPERM behavior for unexpected initial values. `run_setsockopt_test()` verifies that child and parent setsockopt hooks each add `0x10`.

## Dependencies
Dependencies include cgroup v2 test helpers, libbpf link attachment, IPv4 sockets, `SOL_IP/IP_TOS`, and the generated `sockopt_multi` skeleton.

## Integration points
This is an integration test for hierarchical cgroup hook execution. It uses BPF links rather than legacy attach calls so each parent/child hook can be destroyed precisely during the test.

## Risks
The test assumes deterministic hook ordering between child and parent cgroups. Reusing one socket through all scenarios means stale `IP_TOS` state must be overwritten before each check. Error-path expectations depend on exact BPF program validation logic in the companion object.

## Test/build signals
Pass signals are observed values `0x80`, `0x90`, and `0xA0` at the expected stages, expected getsockopt failures for mismatched values, and clean destruction of parent and child BPF links.
