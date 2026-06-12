# Research: sources/linux/include/uapi/linux/socket.h

## Purpose
`socket.h` defines common Linux socket UAPI basics that are shared by many protocol headers: socket address family type storage, generic sockaddr storage, buffer lock flags, and transmit hash policy constants.

## Important APIs/Data Structures
`__kernel_sa_family_t` is the exported address-family type. `struct __kernel_sockaddr_storage` reserves a 128-byte, aligned storage area large enough for supported socket address structures. Constants include `SOCK_SNDBUF_LOCK`, `SOCK_RCVBUF_LOCK`, `SOCK_BUF_LOCK_MASK`, and `SOCK_TXREHASH_DEFAULT`, `SOCK_TXREHASH_DISABLED`, and `SOCK_TXREHASH_ENABLED`.

## Control Flow
There is no executable flow. Protocol-specific socket ABIs embed or cast through sockaddr-compatible structures, and socket option code uses the buffer lock and transmit rehash constants when reporting or applying generic socket settings.

## Dependencies
The header is intentionally small and self-contained, with architecture-sensitive alignment choices embedded in the storage structure.

## Integration Points
Integration points include libc socket headers, protocol UAPI headers such as SCTP and RxRPC, kernel socket option handling, and userspace networking applications.

## Risks
Sockaddr storage size and alignment are ABI guarantees. Changing them would break portable userspace. Buffer lock flags and transmit rehash constants must remain stable because they can be exposed through generic socket options and diagnostics.

## Test/Build Signals
Signals include broad UAPI include builds, libc compatibility checks, structure-size/alignment tests, protocol sockaddr compile tests, and socket option tests for buffer locking and transmit rehash policy.

