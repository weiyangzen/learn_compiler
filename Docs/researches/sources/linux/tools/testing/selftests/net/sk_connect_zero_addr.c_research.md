# Research: sources/linux/tools/testing/selftests/net/sk_connect_zero_addr.c

## Purpose
`sk_connect_zero_addr.c` verifies that an IPv6 TCP client can connect to a listener bound to the unspecified address `[::]` on a fixed port.

## Important APIs and Data Structures
The test uses `fd1` as a listener and `fd2` as a client. Both use a shared `sockaddr_in6 bind_addr` set to family `AF_INET6`, address `::`, and port `20000`.

## Control Flow
The listener socket is created, configured with `SO_REUSEADDR`, bound to `[::]:20000`, and put into listen state. The client socket is created and connects to the same unspecified address structure. Success closes both sockets and returns `0`; any operation failure jumps to cleanup and returns `-1`.

## Dependencies
It depends on IPv6 TCP, wildcard bind/connect semantics, `SO_REUSEADDR`, and standard libc socket APIs.

## Integration Points
The file is a standalone selftest binary for socket core behavior. It complements other fixed-port socket regression tests in the same directory.

## Risks
The fixed port can collide with other processes. The test does not accept the connection, so it only validates connect establishment behavior as far as the kernel allows it to complete.

## Test/Build Signals
Success exits `0` with no output. Failures identify the operation through `error(1, errno, ...)` messages and return nonzero.
