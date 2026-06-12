# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sockopt_sk.c

## Purpose
This file validates cgroup sockopt programs that inspect and modify socket state through `struct bpf_sock`/TCP helpers. It exercises bypassed options, denied options, custom BPF-handled options, page-size optval limits, TCP congestion-name rewriting, zerocopy receive, netlink NULL optval handling, and raw TCP socket edge cases.

## Important APIs/data structures
The main helper is `getsetsockopt()`, which uses a union buffer for byte, u32, congestion-control string, and `struct tcp_zerocopy_receive` payloads. The generated `sockopt_sk` skeleton provides `_setsockopt` and `_getsockopt` cgroup programs. The file uses `setsockopt`, `getsockopt`, `socket`, `calloc`, `bpf_program__attach_cgroup`, and `test__join_cgroup`.

## Control flow
`test_sockopt_sk()` joins `/sockopt_sk` and calls `run_test()`. `run_test()` loads the skeleton, sets page size in BSS, attaches set and get sockopt hooks, and calls `getsetsockopt()`. The helper creates normal AF_INET sockets for IP/TCP/SOL_CUSTOM cases, then switches to AF_NETLINK to test NULL optval length reporting, then opens an AF_INET raw TCP socket to test `TCP_SAVED_SYN` interception.

## Dependencies
Dependencies include cgroup helpers, TCP and netlink headers, generated skeletons, kernel support for TCP zerocopy receive definitions, and availability of the tested socket options.

## Integration points
This test is an integration point between cgroup sockopt BPF, socket protocol implementations, and libbpf skeleton BSS configuration. It checks that BPF-visible sock state and normal kernel sockopt handling interact correctly.

## Risks
Some options have protocol-specific behavior and may vary by kernel configuration. The two-page buffer cases rely on page-size alignment and BPF optval access limits. Congestion-control expectations can depend on available algorithms.

## Test/build signals
Passing signals include expected `EPERM` for `IP_TTL`, BPF-custom optlen/value results, `IP_FREEBIND` rewrite to `0x55`, doubled `SO_SNDBUF` value, `TCP_CONGESTION` becoming `cubic`, expected zerocopy `EINVAL`, netlink optlen reporting, and raw TCP interception behavior.
