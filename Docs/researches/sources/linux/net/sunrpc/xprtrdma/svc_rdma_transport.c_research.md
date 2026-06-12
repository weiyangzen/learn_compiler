# Research: sources/linux/net/sunrpc/xprtrdma/svc_rdma_transport.c

## Purpose

`svc_rdma_transport.c` implements the server RPC/RDMA transport class. It creates listening endpoints, handles RDMA CM events, accepts new client connections, sizes RDMA resources from device and tunable limits, creates QPs/CQs/PDs, posts initial Receives, accepts RDMA connections, and tears down service transports.

## Important APIs and Data Structures

- `svc_rdma_ops` wires RDMA server operations into the generic `svc_xprt` interface.
- `svc_rdma_class` registers the `"rdma"` service transport class.
- `svc_rdma_create()` creates a listening RDMA endpoint.
- `svc_rdma_listen_handler()` handles listener CM events, especially connect requests and address changes.
- `handle_connect_req()` creates a temporary child `svcxprt_rdma` and queues it for accept.
- `svc_rdma_accept()` configures a child transport, creates hardware resources, posts receives, and calls `rdma_accept()`.
- `svc_rdma_free()` drains and releases all class-specific resources.
- `svc_rdma_has_wspace()` reports whether the send path currently has waiters.

## Control Flow

Listener creation validates address family, allocates an `svcxprt_rdma`, marks it as `XPT_LISTENER`, creates an RDMA CM ID, binds and listens, then stores the actual local address. Incoming connect requests are handled in the CM callback: a new child xprt is allocated on the device NUMA node, private data is parsed, remote/local addresses are saved, the client-advertised initiator depth is stored, and the child is queued on the listener accept queue before setting `XPT_CONN`.

`svc_rdma_accept()` removes a child from the listener queue and performs device-specific setup. It registers for device-removal notification, copies tunables into the transport, computes send SGE limits, receive depth, SQ depth, and rdma_rw context needs, allocates a PD and send/receive CQs, creates a reliable-connected QP, qualifies fabric and remote-invalidation support, preposts Receive WRs, builds connection private data, installs the established/disconnected CM handler, and accepts the connection with responder/initiator depth limits.

Teardown disconnects in `svc_rdma_detach()` and releases resources in `svc_rdma_free()`: drain QP, flush the shared workqueue, flush receive queues, destroy R/W, send, and receive context pools, destroy QP/CQs/PD/CM ID, unregister device notification for non-listeners, and free the transport.

## Dependencies

The file depends on RDMA CM and IB verbs, the core SUNRPC service transport layer, address formatting helpers, global server tunables and workqueue from `svc_rdma.c`, Receive posting from `svc_rdma_recvfrom.c`, send and R/W context destructors from `svc_rdma_sendto.c` and `svc_rdma_rw.c`, and RPC/RDMA connection private-data helpers.

## Integration Points

`svc_rdma.c` registers and unregisters `svc_rdma_class`. Generic SUNRPC calls the operation table entries for create, accept, recvfrom, sendto, result payload marking, release context, detach, free, and write-space checks. RDMA CM invokes listener and connection event handlers. Device-removal notification closes active xprts through `svc_rdma_xprt_done()`.

## Risks

- Resource sizing is constrained by both sysctls and device caps; fallback logic that reduces queue depths must leave enough room for receive batch, requests, backchannel requests, and drain WRs.
- Accept error handling must destroy partially initialized hardware resources without racing DTO handlers.
- Address-change handling replaces listener IDs and returns `1` so the old CM ID is destroyed by the CM core.
- The remote port is normalized to zero to preserve duplicate request cache behavior across reconnects.
- Unsupported fabric or zero initiator depth causes connection rejection after resources may already be allocated.

## Test and Build Signals

Coverage should include IPv4 and IPv6 listener creation, bind-to-port-zero behavior, connection acceptance on devices with small QP limits, private-data negotiation, Send With Invalidate enable/disable, address-change events, device removal, disconnect events, and repeated server shutdown with active connections. Tracepoints cover QP errors, PD/QP/fabric/init-depth failures, accepts, and device removal.
