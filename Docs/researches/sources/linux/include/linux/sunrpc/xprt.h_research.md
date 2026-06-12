# Research: sources/linux/include/linux/sunrpc/xprt.h

## Purpose
Declares the SUNRPC client transport abstraction, request slots, congestion/window state, transport security policy, transport classes, operations, and state-bit helpers.

## Important APIs/data structures
`struct rpc_rqst`, `xprtsec_parms`, `rpc_xprt_ops`, `rpc_xprt`, `xprt_create`, and `xprt_class` are central. APIs create/register transports, reserve slots, connect, enqueue transmit/receive, adjust timeouts and congestion windows, complete requests, manage refs, handle backlog, disconnect, lock connect, and toggle state bits.

## Control flow
An RPC task reserves a request slot and transport, prepares and enqueues a request for transmit, waits for a matching XID on the receive queue, updates RTT and congestion state, completes or retries on timeout, then releases the slot and transport.

## Dependencies
Depends on sockets, ktime, krefs, RPC scheduler, XDR buffers, message protocol constants, lightweight queues, net namespaces, service transports for backchannel, and transport implementations.

## Integration points
Implemented by socket, RDMA, local, and TLS-capable transports; consumed by `rpc_clnt`, scheduler, multipath switch, metrics, and backchannel code.

## Risks
State bits, slot accounting, request pinning, congestion control, and XID receive lookup are concurrency-sensitive. Transport security policy and reconnect timeouts alter connection behavior.

## Test/build signals
NFS client traffic over TCP/UDP/RDMA/TLS, timeout/reconnect tests, slot exhaustion, bad-XID accounting, multipath failover, and lockdep/refcount checks are important signals.
