# Research: sources/linux/include/net/inet_connection_sock.h

## Purpose
Defines `inet_connection_sock`, the shared state and APIs for INET connection-oriented protocols, including timers, accept queues, address-family hooks, congestion-control storage, and request-socket handling.

## Important APIs/Data Structures
`struct inet_connection_sock_af_ops` supplies AF-specific transmit, route rebuild, request, child socket, socket option, and MTU callbacks. `struct inet_connection_sock` embeds `inet_sock`, accept queue, bind buckets, retransmit/delack/keepalive timers, RTO/PMTU state, congestion-control and ULP hooks, delayed ACK state, MTU probing state, and private congestion-control storage. APIs manage timers, accept queues, request hashing, listen start/stop, port allocation, PMTU, pingpong ACK mode, ULP detection, and locks.

## Control Flow
Connection setup allocates or clones sockets, hashes requests, queues accepted children, and completes the hashdance. Timers are initialized, reset, cleared, or synchronized depending on retransmit, delayed ACK, zero-window probe, loss probe, or reordering events. Polling checks accept queue state, while listen stop/destroy paths clear queues and timers.

## Dependencies
Depends on timers, polling, sockptr, `inet_sock`, and `request_sock`.

## Integration Points
Used mainly by TCP and related INET protocols. It bridges generic socket state to AF-specific IPv4/IPv6 operations, request socket queues, bind hash tables, congestion control modules, ULP modules, and PMTU updates.

## Risks
Timer state uses release stores for lockless readers; direct writes can race. `inet_csk()` relies on `inet_sock` being the first member. Accept queue fullness is compared with `sk_max_ack_backlog`, and off-by-policy mistakes affect SYN handling. Congestion-control private storage has a fixed size.

## Test/Build Signals
Signals include TCP connect/listen/accept, retransmit and delayed ACK timers, request queue overflow/drop tests, PMTU update paths, ULP attach/detach, and lock initialization for new listener sockets.
