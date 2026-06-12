# Research: sources/linux/include/uapi/linux/rxrpc.h

## Purpose
`rxrpc.h` exposes the AF_RXRPC socket ABI for the RxRPC protocol used by AFS and related distributed filesystem services. It defines socket addresses, control message types, security levels, and protocol abort/error codes.

## Important APIs/Data Structures
`struct sockaddr_rxrpc` identifies RxRPC endpoints with transport family, service ID, transport type, and IPv4/IPv6 addresses. Socket options include security key/keyring, minimum security level, service upgrade, supported control-message discovery, and managed response behavior. `enum rxrpc_cmsg_type` defines control messages for user call IDs, aborts, busy notifications, accept decisions, exclusive calls, security, timestamps, and service upgrades. The header also exports security levels/protocol IDs and abort/error code constants for RX, RXGEN, RXKAD, and RXGK.

## Control Flow
Applications create AF_RXRPC sockets, bind to a `sockaddr_rxrpc`, set security-related options, and exchange calls using sendmsg/recvmsg with RxRPC control messages. The kernel maps those controls to call setup, packet transmission, abort handling, and security negotiation. Servers inspect incoming calls and accept, reject, abort, or upgrade service handling through the defined CMSG values.

## Dependencies
The header depends on Linux integer types and IPv4/IPv6 address definitions from `linux/in.h` and `linux/in6.h`.

## Integration Points
Integration points include the in-kernel RxRPC stack, AFS clients/servers, keyrings for security material, socket tooling, and packet analyzers that understand RxRPC abort and security codes.

## Risks
RxRPC is stateful and security-sensitive. Incorrect control-message handling can abort the wrong call, leak call IDs, or negotiate an unintended security level. Error-code compatibility matters because peer implementations and filesystems interpret numeric abort reasons directly.

## Test/Build Signals
Signals include AF_RXRPC userspace build tests, socket option round trips, client/server call exchange tests, CMSG parsing tests, keyring/security negotiation checks, and wire-level tests that verify abort codes and service IDs match expectations.

