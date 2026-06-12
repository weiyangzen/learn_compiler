# Research: sources/linux/tools/testing/selftests/net/tcp_ao/connect-deny.c

## Purpose

`connect-deny.c` verifies that TCP-AO rejects or times out connections when peers have missing, mismatched, or partially incompatible AO key configuration. It also checks the expected TCP-AO counters and trace events for those failure modes.

## Important APIs and Data Structures

The main helpers are `test_add_key_maclen`, `try_accept`, `server_fn`, `try_connect`, and `client_fn`. `try_accept` prepares the listener side, optionally installs a key, polls for accept readiness or counter changes, accepts only when expected, and checks netstat/socket/key counters. `try_connect` prepares the client side, optionally installs a key, attempts the connection through `test_skpair_connect_poll`, and verifies expected failure or success.

The state shared across threads is `static volatile int sk_pair`, used to propagate connect/accept failures. The `fault(type)` macro compares expected outcomes such as `FAULT_TIMEOUT` and `FAULT_KEYREJECT`.

## Control Flow

Server and client threads walk the same port sequence. Each port represents one scenario: AO client to non-AO server, non-AO client to AO server, wrong password, wrong receive ID, wrong send ID, different MAC length, wrong address, distinct send/receive IDs, and prefix matches. The client side also registers expected ftrace events for several failures. Both sides synchronize before setup, before counter checks, and before close.

## Dependencies

The file depends on `aolib.h`, TCP-AO socket options, shared netstat/counter helpers, synchronized two-thread test setup, optional ftrace support, and both IPv4/IPv6 compile variants. It uses TCP-AO counters such as `TCPAOKeyNotFound`, `TCPAORequired`, `TCPAOBad`, and `TCPAOGood`.

## Integration Points

It integrates with the TCP-AO selftest framework through `test_init(22, ...)`, trace expectation wrappers, counter assertion helpers, and socket-pair polling helpers. It exercises the kernel's SYN/SYN-ACK AO validation and listener key lookup paths.

## Risks

Failure expectations depend on timing: some bad handshakes manifest as timeout, key rejection, or connection refusal. Trace checks are optional when ftrace is unavailable, so counter checks remain the primary signal. The port sequence must remain perfectly aligned between server and client.

## Test and Build Signals

Build produces IPv4 and IPv6 variants. Runtime success is a series of `test_ok` lines for prevented connections, expected timeouts/refusals, successful prefix/different-ID cases, counter increments, and no unexpected ftrace events.
