# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_destroy.c

## Purpose
This test validates BPF socket destruction helpers from iterator programs for TCP and UDP client/server sockets. It verifies post-destroy socket behavior and includes negative verifier/load coverage.

## Important APIs/data structures
The test uses `sock_destroy_prog` and `sock_destroy_prog_fail` skeletons. `start_iter_sockets()` attaches an iterator program with `bpf_program__attach_iter()`, creates an iterator FD, and drains it to run the BPF program over sockets. BSS field `serv_port` selects server-side sockets for some programs.

## Control flow
`test_sock_destroy()` loads the skeleton, joins a cgroup, attaches a connect hook, creates a dedicated netns, and runs TCP client, TCP server, UDP client, and UDP server subtests. Each creates sockets, triggers normal traffic where needed, runs the relevant iterator destroy program, and verifies subsequent operations fail with expected errors. It then runs the expected-failure skeleton tests.

## Dependencies
Dependencies include netns creation through `ip`, cgroup helpers, IPv6 loopback, BPF iterators, socket destroy helper support, reuseport UDP helpers, and generated skeletons.

## Integration points
The file integrates cgroup connect hooks, BPF socket iterators, and live socket lifecycle behavior. It uses network helpers for servers and clients and `RUN_TESTS()` for the failure skeleton.

## Risks
Error codes differ by protocol and side: TCP client expects `ECONNABORTED`, TCP server expects `ECONNRESET`, UDP client intentionally avoids checking a specific code, and UDP server reads expect `ECONNABORTED`. Iterator execution depends on fully draining the iterator FD.

## Test/build signals
Passing requires iterator attachment/read success, expected send/read failures after destruction, all reuseport UDP sockets destroyed, and `sock_destroy_prog_fail` producing the expected verifier/load outcomes.
