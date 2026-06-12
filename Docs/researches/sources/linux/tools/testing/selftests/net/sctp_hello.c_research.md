# Research: sources/linux/tools/testing/selftests/net/sctp_hello.c

## Purpose
`sctp_hello.c` is a small SCTP client/server helper used by namespace and VRF tests. It opens SCTP stream sockets, optionally binds client or server endpoints, and performs a minimal connect/accept exchange.

## Important APIs and Data Structures
`set_addr` fills either `sockaddr_in` or `sockaddr_in6` inside a `sockaddr_storage`. `do_client` implements client mode. `main` parses `server` or `client` mode and implements server setup. The important socket APIs are `socket(..., SOCK_STREAM, IPPROTO_SCTP)`, `bind`, `connect`, `listen`, `accept`, `recv`, `close`, and server-side `SO_BINDTODEVICE`.

## Control Flow
Client mode expects `client -4|-6 IP PORT [IP PORT]`. It creates an SCTP socket, optionally binds to a supplied local address and port, connects to the destination, performs a zero-length receive, and closes. Server mode expects `server -4|-6 IP PORT [IFACE]`. It optionally binds the listener to an interface, binds the address, listens, accepts one client, and exits.

## Dependencies
The program depends on SCTP kernel support, SCTP userspace protocol constants from system headers, libc socket APIs, and optional `SO_BINDTODEVICE` privileges. `sctp_vrf.sh` loads SCTP modules and runs this helper across namespaces.

## Integration Points
It is a test fixture for `sctp_vrf.sh`, which uses it to prove whether clients in specific VRFs can reach servers bound or unbound to VRF-related devices.

## Risks
Error reporting is intentionally simple and often returns `-1` after printing a generic message. Accepted connections exchange no application payload, so the test validates association setup rather than data transfer. Socket cleanup is incomplete on some early client bind failures.

## Test/Build Signals
A successful client or server path exits `0`. Failures print messages such as `failed to create socket`, `failed to bind to address`, `failed to connect`, or `failed to accept new client` and return nonzero.
