# Research: sources/gcc/libgm2/libm2pim/sckt.cc

## Purpose
This file wraps a small TCP socket API for GNU Modula-2. It exposes enough server and client functionality to create listening sockets, accept connections, inspect peer information, and initiate outbound TCP connections from Modula-2 code.

## Important APIs/Data Structures
The server-side state carrier is `tcpServerState`, which stores a hostname buffer, `struct hostent *hp`, `sockaddr_in sa` and `isa`, a socket descriptor, and a port number. The client-side mirror is `tcpClientState`, with hostname, `hostent`, `sockaddr_in`, socket descriptor, and port. Exported APIs are `tcpServerEstablishPort`, `tcpServerEstablish`, `tcpServerAccept`, `tcpServerPortNo`, `tcpServerSocketFd`, `getLocalIP`, `tcpServerIP`, `tcpServerClientIP`, `tcpServerClientPortNo`, `tcpClientSocket`, `tcpClientSocketIP`, `tcpClientConnect`, `tcpClientPortNo`, `tcpClientSocketFd`, and `tcpClientIP`.

## Control Flow
`tcpServerEstablishPort` allocates server state, ignores `SIGPIPE`, resolves the local hostname, repeatedly creates a TCP socket, binds it to `portNo + p`, and then calls `listen`. `tcpServerEstablish` is a convenience wrapper that starts from `PORTSTART` (7000). After a client connects, `tcpServerAccept` calls `accept` and leaves the peer address in `isa` for later queries. On the client side, `tcpClientSocket` resolves a hostname and populates a `sockaddr_in`, while `tcpClientSocketIP` does the same from a raw IP value; both defer the actual connection step to `tcpClientConnect`. Accessor functions then expose port numbers, descriptors, and IP fields back to the caller.

## Dependencies
The file depends on `config.h`, `m2rts.h`, POSIX socket headers, DNS lookup via `gethostbyname`, signal handling for `SIGPIPE`, and standard C library memory and string functions. All real socket functionality is compiled only when `HAVE_SYS_SOCKET_H` is defined.

## Integration Points
This module is the libm2pim networking boundary for TCP stream sockets. Other Modula-2 components can treat `tcpServerState *` and `tcpClientState *` as opaque handles and call back into these wrappers for lifecycle steps and socket metadata. Module registration integrates it into the gm2 runtime startup sequence.

## Risks
The error policy is aggressive: many failures call `ERROR(...)`, which prints and exits the entire process rather than returning an error to the caller. The bind retry loop initializes `n = 0` but never increments it, so the intended `NOOFTRIES` bound is ineffective and a persistent bind failure can loop indefinitely while `p` keeps increasing. Several APIs expose raw network-order values directly: `tcpServerClientPortNo` returns `sin_port` without `ntohs`, and the IP accessors use raw integer copies with host-endianness assumptions. The code also uses legacy `gethostbyname`, never frees allocated state, and does not expose socket-close helpers.

## Test/Build Signals
Build success depends on the presence of socket headers and networking libraries supplied by the platform toolchain. Useful runtime validation would cover server bind retries, accept/connect round-trips, peer IP/port reporting, and behavior when the peer disconnects and `SIGPIPE` would normally fire. The source has no internal tests; constructor registration and successful linkage into `libm2pim` are the file-local signals.
