# Research: sources/linux/net/rxrpc/local_object.c

## Purpose
This file manages RxRPC local transport endpoints. A local endpoint wraps a UDP socket, the RxRPC I/O thread attached to that socket, local address identity, client connection state, service binding state, receive queues, and reference/use counts. It is the bridge between AF_RXRPC call/connection logic and the kernel UDP tunnel endpoint.

## Important APIs and Data Structures
The central structure is `struct rxrpc_local`, allocated by `rxrpc_alloc_local()` and keyed by `struct sockaddr_rxrpc` without considering the RxRPC service id. Public helpers include `rxrpc_lookup_local()`, `rxrpc_get_local()`, `rxrpc_get_local_maybe()`, `rxrpc_put_local()`, `rxrpc_use_local()`, `rxrpc_unuse_local()`, `rxrpc_destroy_local()`, `rxrpc_destroy_all_locals()`, and `rxrpc_local_dont_fragment()`. `rxrpc_open_socket()` configures the UDP socket with `UDP_ENCAP_RXRPC`, receive-error handling, PMTU behavior, and a per-endpoint I/O thread.

## Control Flow
Endpoint lookup takes `rxnet->local_mutex`, scans `rxnet->local_endpoints`, rejects service socket sharing, and either reuses an active endpoint or allocates and opens a new one. Opening creates a UDP socket, installs `rxrpc_encap_rcv()`/`rxrpc_encap_err_rcv()` tunnel callbacks, enables ICMP/ICMPv6 error reception, sets "do not fragment", then starts `rxrpc_io_thread()`. Active users hold both a refcount and an `active_users` count; dropping the final active use stops the I/O thread. Destruction removes the endpoint from the namespace list, cleans connections, shuts down/releases the UDP socket, purges queues, and drains page-frag transmit cache.

## Dependencies
This code depends on UDP tunnel support, IPv4/IPv6 ICMP error plumbing, socket APIs, RCU, IDR connection ids, timers, RxRPC I/O-thread code, client/service connection cleanup, tracing, and `struct rxrpc_net` namespace storage from `ar-internal.h`.

## Integration Points
Local endpoints are consumed by call, connection, peer, output, and input paths. The UDP tunnel callbacks feed received packets and errors into RxRPC. The local endpoint list is exposed through `/proc/net/rxrpc/locals`, and endpoint lifecycle participates in per-net namespace teardown.

## Risks
The lookup key deliberately ignores service id, so service bind conflicts must remain explicit. Socket teardown can sleep and must not run in RCU/bottom-half context. Reference count and active-use count are distinct; confusing them can leak endpoints or stop an I/O thread too early. Replacing a dying endpoint can still fail if the old UDP bind remains live.

## Test and Build Signals
Build signals include `CONFIG_AF_RXRPC`, optional IPv6 support, and successful compilation of UDP tunnel callbacks. Runtime signals include creating client and service sockets, bind conflict behavior, I/O thread startup/shutdown, ICMP error delivery, `/proc/net/rxrpc/locals` contents, leak checks in `rxrpc_destroy_all_locals()`, and successful packet transmission through the local UDP socket.
