# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_post_bind.c

## Purpose
This test validates cgroup post-bind hooks for IPv4 and IPv6 sockets. It covers attach-type mismatch rejection, bind denial, successful binds, and retry behavior after a BPF-denied bind.

## Important APIs/data structures
`struct sock_post_bind_test` stores a description, raw BPF instruction array, expected and actual attach types, socket domain/type, bind IP/port, retry port, and expected result enum. Programs are loaded as `BPF_PROG_TYPE_CGROUP_SOCK` with `expected_attach_type` and attached to `BPF_CGROUP_INET4_POST_BIND` or `BPF_CGROUP_INET6_POST_BIND`.

## Control flow
`test_sock_post_bind()` joins `/post_bind`, creates a netns object, and runs each table entry as a subtest. `run_test()` loads a raw BPF program, attempts attach, and if attach is expected to succeed calls `bind_sock()`. `bind_sock()` creates a socket, builds IPv4 or IPv6 sockaddr, calls `bind()`, interprets `EPERM` as BPF rejection, and optionally retries with another port.

## Dependencies
Dependencies include cgroup helpers, raw BPF instruction macros, netns helper `netns_new()`, IPv4/IPv6 sockets, and post-bind cgroup hook support.

## Integration points
The file integrates cgroup post-bind hooks with the regular bind syscall and verifies both load-time `expected_attach_type` and runtime attach-type enforcement.

## Risks
Port conflicts can affect fixed-port cases if isolation fails. Attach mismatch cases must be interpreted separately from bind rejection. IPv6 instruction arrays compare selected address words and host/network byte order constants, so UAPI layout changes would affect behavior.

## Test/build signals
Passing requires expected rejection for mismatched attach types, expected `EPERM` for deny cases, success for allow cases, and retry success or retry rejection matching each table entry.
