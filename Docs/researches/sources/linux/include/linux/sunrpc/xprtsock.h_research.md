# Research: sources/linux/include/linux/sunrpc/xprtsock.h

## Purpose
Declares the socket transport provider for SUNRPC clients, reserved-port defaults, TCP receive/transmit state, and socket callback state.

## Important APIs/data structures
`init_socket_xprt()`, `cleanup_socket_xprt()`, reserved-port macros, `struct sock_xprt`, and TCP socket state bits such as `XPRT_SOCK_CONNECTING`, `DATA_READY`, `WAKE_WRITE`, and `IGNORE_RECV` are central.

## Control flow
Socket transport initialization registers providers. A `sock_xprt` tracks socket pointers, source address/port, TCP record receive offsets, transmit offset, connect/error/receive workers, handshake completion, buffer sizes, callbacks, and timeout policy while generic transport code drives connect/send/receive.

## Dependencies
Depends on RPC transport and scheduler types, sockets, sock callbacks, workqueues, completions, mutexes, sockaddr storage, and TCP record-marking constants.

## Integration points
Implements UDP/TCP/TLS-backed RPC client transports used by NFS, lockd, and rpcbind clients.

## Risks
Socket callback replacement/restoration, TCP partial record parsing, connect worker state, and reserved-port handling are race-prone. Buffer size tuning affects retransmit and throughput behavior.

## Test/build signals
RPC over TCP/UDP/TLS tests, reconnect/error worker paths, reserved source port tests, TCP fragmentation tests, and socket transport module init/cleanup are useful signals.
