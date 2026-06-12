# Research: sources/linux/tools/testing/selftests/net/sk_bind_sendto_listen.c

## Purpose
`sk_bind_sendto_listen.c` is a regression test for IPv6 TCP socket state transitions around bind, `MSG_FASTOPEN` send attempts, address reuse, and `listen`.

## Important APIs and Data Structures
The test uses two IPv6 stream sockets, `fd1` and `fd2`, both targeting `[::]:20000` with `SO_REUSEADDR`. The only explicit data structure is a `sockaddr_in6 bind_addr` initialized to the unspecified IPv6 address and fixed port.

## Control Flow
The first socket is created, marked reusable, bound, and used in a zero-length `sendto(..., MSG_FASTOPEN, ...)` to its own bound address. A second socket repeats creation, reuse, and bind. Its `MSG_FASTOPEN` send is expected to fail; if it succeeds, the test fails. The second socket then calls `listen`, and the program closes both sockets on success.

## Dependencies
It depends on IPv6 TCP sockets, `SO_REUSEADDR`, TCP Fast Open send semantics through `MSG_FASTOPEN`, and libc networking APIs.

## Integration Points
This is a standalone compiled kselftest binary. It is intended to catch kernel regressions in bind/listen/TFO interactions for sockets sharing an IPv6 wildcard address.

## Risks
The test uses fixed port `20000`, so a conflicting process or prior leaked socket can cause false failure. It treats any first `MSG_FASTOPEN` error as fatal and any second success as fatal, making it tightly coupled to the expected kernel behavior.

## Test/Build Signals
Success is silent and exits `0`. Failures report the failing operation through `error(1, errno, ...)` and return `-1` on cleanup paths.
