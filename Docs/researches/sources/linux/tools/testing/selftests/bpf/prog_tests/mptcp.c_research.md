# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/mptcp.c

## Purpose
Tests BPF integration with MPTCP sockets: sockops metadata, converting TCP sockets to MPTCP, subflow sockopt behavior, and sockmap rejection/fallback behavior.

## Important APIs/data structures
Uses `mptcp_sock.skel.h`, `mptcpify.skel.h`, `mptcp_subflow.skel.h`, `mptcp_sockmap.skel.h`, cgroup helpers, `IPPROTO_MPTCP`, `SOL_MPTCP`, `MPTCP_INFO`, and local `struct __mptcp_info`/`struct mptcp_storage` mirrors.

## Control flow
`test_base()` compares plain TCP and MPTCP server connections through a sockops program and socket storage. `test_mptcpify()` attaches a program for the current pid and verifies a normal TCP server connection becomes MPTCP. `test_subflow()` creates a netns, MPTCP endpoint, and cgroup programs, waits for subflows, then checks mark and congestion-control behavior. `test_mptcp_sockmap()` attaches sockmap programs, tests fallback redirect with non-MPTCP clients to an MPTCP listener, and verifies MPTCP sockets are rejected by sockmap updates.

## Dependencies
Requires kernel MPTCP support, `ip mptcp`, cgroups, network namespace helpers, local IPv4 networking, and generated skeletons.

## Integration points
Connects BPF sockops, cgroup sockopt programs, socket storage, MPTCP endpoint management, and sockmap/sk_skb verdict behavior.

## Risks
MPTCP support and iproute2 feature availability are environment-sensitive; `endpoint_init()` skips when `ip mptcp` is unsupported. Socket timing for subflow creation uses polling up to five seconds.

## Test/build signals
Passing signals include correct socket-storage fields for TCP/MPTCP, MPTCP protocol and info flags after mptcpify, expected mark/congestion-control values for subflows, successful fallback sockmap redirect, and `-EOPNOTSUPP` for MPTCP sockmap updates.
