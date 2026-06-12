# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/sock_addr.c

## Purpose
This large table-driven selftest validates cgroup socket-address hooks across bind, connect, sendmsg, recvmsg, getsockname, and getpeername for IPv4, IPv6, and Unix sockets. It verifies address rewriting, source address rewriting, denial paths, attach/load rejection for wrong attach types, and both userspace and kernel-initiated socket operations.

## Important APIs/data structures
The main table type is `struct sock_addr_test`, which stores test type, skeleton load/destroy functions, attach type, operation table, socket family/type, requested and expected addresses/ports, expected source address, and expected result. `struct sock_ops` abstracts user-space syscalls versus BPF-triggered kernel operations. Macros `BPF_SKEL_FUNCS` and `BPF_SKEL_FUNCS_RAW` generate loader/destroyer functions for many skeletons. `sock_addr_kern` provides BPF programs used by `run_bpf_prog()` to exercise kernel-side socket calls through `bpf_prog_test_run_opts()`.

## Control flow
`test_sock_addr()` joins a cgroup, creates and enters a dedicated netns with veth and loopback addressing, loads the kernel-operation skeleton, and iterates the `tests[]` matrix. Each row loads/attaches the requested cgroup program, dispatches to `test_bind()`, `test_connect()`, `test_xmsg()`, `test_getsockname()`, or `test_getpeername()`, compares returned addresses with `cmp_addr()`/`cmp_sock_addr()`, and checks the expected result enum. Kernel operation paths route socket operations through BPF test-run programs such as `kernel_bind`, `kernel_connect`, and `kernel_sendmsg`.

## Dependencies
The file depends on many generated skeletons for cgroup address hooks, `network_helpers.h`, cgroup helpers, netns management through `ip`, veth creation, IPv4/IPv6 loopback setup, Unix domain sockets, and BPF test-run support for the kernel-operation harness.

## Integration points
It integrates cgroup address attach types (`BPF_CGROUP_INET*_BIND`, `CONNECT`, `UDP*_SENDMSG`, `UDP*_RECVMSG`, `*_GETSOCKNAME`, `*_GETPEERNAME`, and Unix variants) with real socket operations. The abstraction over `struct sock_ops` lets the same expectation table test user syscalls and in-kernel socket helper paths.

## Risks
The table is large and sensitive to address-family-specific behavior, especially IPv6 wildcard handling, IPv4-mapped IPv6 sendmsg behavior, Unix sockaddr lengths, and attach-type validation. Netns/veth setup failures can invalidate many cases. Some code paths intentionally expect load or attach failure; a missing skeleton or unexpected verifier change can look similar without careful assertion messages.

## Test/build signals
Passing requires each subtest to load/attach or reject exactly as expected, socket operations to return `SUCCESS`, `EPERM`, or `ENOTSUPP` as tabled, and local/peer/source addresses to match expected rewrites. Build requires all named generated skeleton headers and the shared `sock_addr_kern` BPF object.
