# Research: sources/linux/tools/testing/selftests/net/tcp_inq.c

## Purpose
This program demonstrates and tests the `TCP_INQ` socket option and `TCP_CM_INQ` control message. It verifies that after a partial receive, the control message reports the expected number of bytes still queued in the TCP receive queue.

## Important APIs/Data Structures
- `setup_loopback_addr()` fills IPv4 or IPv6 loopback sockaddr storage with the selected port.
- `start_server()` accepts a connection and sends `BUF_SIZE` bytes.
- `TCP_INQ` enables receive-queue reporting.
- `TCP_CM_INQ` is the cmsg type parsed from `recvmsg()`.
- `BUF_SIZE` is 8192; the client reads half and expects the other half in `inq`.

## Control Flow
`main()` parses `-4`, `-6`, and `-p`, creates a loopback listener, starts `start_server()` in a pthread, connects a client socket, enables `TCP_INQ`, and calls `recvmsg()` with a control buffer while reading `BUF_SIZE / 2` bytes. It walks control messages looking for `SOL_TCP/TCP_CM_INQ` and fails unless the reported in-queue count equals `BUF_SIZE - received`.

## Dependencies
The test depends on pthreads, IPv4/IPv6 loopback, TCP socket control messages, `TCP_INQ` kernel support, and normal stream socket APIs. It provides fallback numeric definitions for `TCP_INQ` and `TCP_CM_INQ`.

## Integration Points
This is a standalone net selftest binary. It may be run for IPv4 or IPv6 by the selftest harness and does not use the larger shell `lib.sh` infrastructure.

## Risks
The server sleeps before closing because `TCP_INQ` can overestimate by one byte when a FIN is already queued; changing that timing could reintroduce flakiness. The server buffer is allocated but not initialized, which is fine because content is irrelevant. The accepted address variable is IPv4-specific even when the listener is IPv6, but only length and accept mechanics matter here.

## Test/Build Signals
Compilation needs pthread support. Runtime success prints `PASSED` and exits zero. Failures occur on missing control message, truncated control data, wrong queue length, or ordinary socket setup errors.
