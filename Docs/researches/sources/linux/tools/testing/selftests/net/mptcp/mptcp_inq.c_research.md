# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_inq.c

## Purpose

`mptcp_inq.c` is a C selftest helper for validating `TCP_INQ` control-message and ioctl behavior on MPTCP sockets, including mixed TCP/MPTCP sender or receiver protocol selection. It starts a local client/server pair in separate child processes, sends bounded and large data streams, and asserts that `TCP_CM_INQ`, `FIONREAD`, `TIOCOUTQ`, and `SIOCOUTQNSD` report consistent queue state and FIN accounting.

## Important APIs and Data Structures

- Command-line options: `-6` selects IPv6 loopback, `-t tcp|mptcp` selects the client socket protocol, and `-r tcp|mptcp` selects the listener socket protocol.
- Global protocol state: `pf`, `proto_tx`, and `proto_rx` drive address family and `socket()` protocol arguments.
- Socket helpers: `sock_listen_mptcp()` and `sock_connect_mptcp()` create loopback stream sockets using `getaddrinfo()`, `bind()`, `listen()`, and `connect()`.
- Queue/inq APIs: `wait_for_ack()` polls `TIOCOUTQ` and `SIOCOUTQNSD`; `process_one_client()` uses `FIONREAD`, `setsockopt(TCP_INQ)`, `recvmsg()`, and `TCP_CM_INQ` ancillary data.
- Synchronization: `socketpair(AF_UNIX, SOCK_DGRAM, ...)` passes short control messages and expected byte counts between parent, server child, and client child.

## Control Flow

`main()` parses options, creates a Unix socketpair, forks a server, waits for the server's `"conn"` readiness message, then forks the client. The server binds `127.0.0.1:15432` or `[::1]:15432`, accepts one connection, enables `TCP_INQ`, and calls `process_one_client()`. The client connects with the selected transmit protocol and runs `connect_one_server()`.

The transfer has three phases. First, the client sends a random short buffer after the server requests `"xmit"`; the server waits until `FIONREAD` equals the expected size, reads one byte, checks that `TCP_CM_INQ` reports the remaining bytes, then drains the remainder. Second, the server requests `"huge"` and the client sends 1 MiB to 17 MiB of data; every `recvmsg()` checks that reported inq does not exceed remaining expected bytes. Third, the server requests `"shut"`, the client waits for queued data to be acknowledged, sends one final byte, closes, and informs the server; the server validates FIN-sensitive `TCP_CM_INQ` values around the last byte and EOF.

The parent reaps both children with `waitpid()` and maps child exit or signal status through `rcheck()`.

## Dependencies

- Linux MPTCP protocol constants (`IPPROTO_MPTCP`, `SOL_MPTCP`) with local fallbacks for older headers.
- Linux TCP queue and inq interfaces from `<linux/tcp.h>` and `<linux/sockios.h>`.
- Loopback networking in the current namespace and MPTCP kernel support when using MPTCP protocol mode.
- `mptcp_sockopt.sh` invokes this helper inside a prepared namespace for both IPv4 and IPv6 where supported.

## Integration Points

This program is a compiled helper consumed by the MPTCP shell selftests, especially `mptcp_sockopt.sh` via `do_tcpinq_tests()`. It shares conventions with `mptcp_sockopt.c`: local forked client/server, loopback port `15432`, fallback protocol constants, and hard `assert()` checks. Its exit code feeds kselftest TAP reporting in the shell harness.

## Risks

- The test relies on timing loops and `alarm(15)`; slow or instrumented kernels may trip timeouts.
- `assert()` is used for protocol invariants and IPC reads, so builds with `NDEBUG` would weaken the test.
- The fixed port `15432` can conflict inside a namespace if another process is already listening.
- Queue state is asynchronous; `wait_for_ack()` bounds waits but cannot eliminate all scheduling sensitivity.
- Mixed TCP/MPTCP modes depend on kernel fallback behavior and header/library support for `IPPROTO_MPTCP`.

## Test and Build Signals

Successful execution exits `0`; failures generally terminate through `assert()`, `xerror()`, or `die_perror()`. The shell harness records pass/fail as `TCP_INQ: ...` subtests. Build must provide standard libc networking headers plus Linux TCP/MPTCP definitions or use the local constant fallbacks.
