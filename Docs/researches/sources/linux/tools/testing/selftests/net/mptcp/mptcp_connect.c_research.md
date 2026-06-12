# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_connect.c

## Purpose
`mptcp_connect.c` is the primary MPTCP traffic generator/receiver helper. It can listen or connect using MPTCP or TCP, copy data using poll/read-write, mmap, sendfile, or splice paths, test socket options/control messages, handle disconnect/reconnect loops, and verify peer/local socket address behavior.

## Important APIs/Data Structures
- Global `cfg_*` options control mode, protocol, address family, buffers, marks, input file, repeats, truncation, peeking, join/remove behavior, and timing.
- `enum cfg_mode` selects poll, mmap, sendfile, or splice I/O.
- `enum cfg_peek` selects no peek, save-with-peek, or save-after-peek behavior.
- `struct cfg_cmsg_types`, `struct cfg_sockopt_types`, `struct tcp_inq_state`, and `struct wstate` carry ancillary, sockopt, TCP_INQ, and write-state configuration.
- Core functions include `sock_listen_mptcp`, `sock_connect_mptcp`, `copyfd_io*`, `main_loop_s`, `main_loop`, and option parsers.

## Control Flow
`main` parses options, initializes RNG/signals, then runs either server or client loop. Server mode listens, accepts, copies stdin/socket data to output, and optionally keeps the peer open. Client mode connects, applies options, performs data copying with the selected I/O backend, optionally disconnects/repeats, and exits with transfer status.

## Dependencies
It depends on Linux MPTCP protocol number 262, TCP ULP behavior, socket options, poll, mmap, sendfile, splice, getaddrinfo/nameinfo, signals, and kernel support for selected features such as MPTFO or transparent sockets.

## Integration Points
`mptcp_connect.sh`, `diag.sh`, and small mode wrapper scripts run this binary inside network namespaces. It is built by `mptcp/Makefile` and forms the traffic source for many MPTCP selftests.

## Risks
The helper intentionally covers many kernel paths, making option interactions complex. Nonblocking I/O, truncation, peeking, and repeated disconnect logic are timing-sensitive. Some socket options are feature-dependent and require careful skip handling in callers.

## Test/Build Signals
Build success produces `mptcp_connect`. Runtime success is zero exit and byte-identical transfer files checked by shell harnesses; failures print detailed `xerror` diagnostics.
