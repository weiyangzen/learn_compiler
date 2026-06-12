# Research: sources/linux/tools/testing/selftests/net/netfilter/connect_close.c

## Purpose
`connect_close.c` is a TCP churn helper that repeatedly opens nonblocking loopback connections and repeatedly accepts/closes listeners on the same port. It is designed to generate rapid connect/close activity for netfilter tests.

## Important APIs/Data Structures
The program uses an `opts` struct with timeout and port, defaults to port `12345` and runtime `10` seconds. It uses `socket`, `fcntl(O_NONBLOCK)`, `connect`, `bind`, `listen`, `accept`, `SO_REUSEADDR`, `SO_REUSEPORT`, `fork`, and `alarm`.

## Control Flow
`main()` parses `-t` and `-p`, forks, and runs `accept_loop()` in the parent and `connect_loop()` in the child. Each loop installs an alarm timeout and repeatedly creates or accepts loopback TCP sockets until the alarm handler exits.

## Dependencies
It depends only on standard libc/POSIX socket APIs and IPv4 loopback. No netfilter API is used directly.

## Integration Points
The Makefile builds it as a generated helper. Netfilter scripts can use it to create local connection lifecycle pressure.

## Risks
The helper intentionally ignores many transient socket errors inside the loops, making it useful for load generation but not detailed diagnostics. Parent and child exit paths are independent through `_exit()` in the signal handler.

## Test/Build Signals
Normal timeout exits `0` from the alarm handler. Fork failure returns `111`; unexpected signal exits nonzero.
