# Research: sources/linux/tools/testing/selftests/net/netfilter/sctp_collision.c

## Purpose
This C helper creates a controlled SCTP client/server collision scenario using `SOCK_SEQPACKET`. It is intended for netfilter or conntrack tests that need simultaneous SCTP association setup and data exchange between fixed endpoints.

## Important APIs/Data Structures
The program uses `struct sockaddr_in`, `socket(AF_INET, SOCK_SEQPACKET, IPPROTO_SCTP)`, `bind()`, `listen()`, `connect()`, `sendto()`, `recvfrom()`, and `SO_RCVTIMEO`. Command-line arguments select `server` or `client`, local IP/port, and remote IP/port.

## Control Flow
Both modes create and bind an SCTP socket, listen, set a 25-second receive timeout, and populate the peer address. Server mode sleeps to allow the client INIT, connects to the peer, receives a message, and sends it back. Client mode waits briefly for server readiness, connects, delays to reproduce the targeted collision window, sends `hello`, and expects the echo.

## Dependencies
Build dependencies are standard C library headers and SCTP kernel/userspace header availability through `<arpa/inet.h>` and protocol constants. Runtime requires SCTP kernel support and permission to bind the requested addresses.

## Integration Points
This is a companion binary for netfilter selftests, especially scripts that exercise SCTP conntrack or queue paths. Its stdout messages provide simple role-specific completion signals.

## Risks
The sleep-based timing is deliberately approximate and may be fragile on slow or heavily loaded systems. It is IPv4-only and returns `-1` on most errors, which shell callers must interpret as failure.

## Test/Build Signals
Usage errors print the expected argument form. Success prints `Server: sent!` or `Client: rcvd!` and exits `0`; socket, bind, listen, connect, send, or receive failures print a diagnostic and return nonzero.
