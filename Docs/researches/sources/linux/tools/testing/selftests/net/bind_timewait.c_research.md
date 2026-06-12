# Research: sources/linux/tools/testing/selftests/net/bind_timewait.c

## Purpose
This kselftest verifies that rebinding a TCP socket to a port still occupied by a TIME_WAIT socket fails with `EADDRINUSE`, for both loopback and wildcard IPv4 bind addresses.

## Important APIs/Data Structures
The fixture stores a `sockaddr_in` and length. Variants use `INADDR_LOOPBACK` and `INADDR_ANY`. `create_timewait_socket()` creates a server, connects a client, accepts, then closes endpoints to produce TIME_WAIT state on the bound port.

## Control Flow
Setup initializes an ephemeral IPv4 address. The helper binds/listens on port 0, discovers the selected port with `getsockname`, connects, accepts, and closes. The test then creates a new TCP socket and attempts to bind to the same address/port, expecting `bind()` to fail with `EADDRINUSE`.

## Dependencies
It depends on IPv4 TCP loopback behavior, TIME_WAIT state creation, and kselftest harness.

## Integration Points
The top-level net Makefile builds it under `TEST_GEN_PROGS`. It documents TCP bind conflict behavior around TIME_WAIT sockets.

## Risks
TIME_WAIT ownership can be timing-sensitive, but immediate close of connected TCP endpoints should reliably create the state. The test does not set reuse options, by design.

## Test/Build Signals
Pass means the second `bind()` returns `-1` and `errno == EADDRINUSE` for both variants. A successful rebind indicates a regression in bind conflict checks.
