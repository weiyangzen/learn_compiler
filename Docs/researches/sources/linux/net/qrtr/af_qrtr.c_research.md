# Research: sources/linux/net/qrtr/af_qrtr.c

## Purpose
Implements the AF_QIPCRTR socket protocol and core QRTR endpoint router. It parses QRTR wire headers, tracks endpoint nodes and local ports, routes local/remote/broadcast traffic, enforces flow control, and registers the socket family.

## Important APIs/Data Structures
- `struct qrtr_sock` embeds `struct sock` and stores local/peer `sockaddr_qrtr`.
- `struct qrtr_node` represents a remote endpoint with an endpoint callback, node id, flow-control xarray, receive queue, and broadcast-list item.
- `struct qrtr_tx_flow` tracks pending data messages and waiters for `QRTR_TYPE_RESUME_TX`.
- `qrtr_endpoint_register()`, `qrtr_endpoint_unregister()`, and `qrtr_endpoint_post()` are the transport-facing API.
- `qrtr_sendmsg()`, `qrtr_recvmsg()`, `qrtr_bind()`, `qrtr_connect()`, and release/ioctl/poll handlers implement socket operations.

## Control Flow
Transport drivers register an endpoint, which creates a node and optionally assigns a node id. Incoming bytes enter `qrtr_endpoint_post()`, are validated as v1 or v2 QRTR packets, copied into an skb, and either consume resume-TX control, assign bridged node ids, or enqueue to the destination local port. Local ports are managed by an allocating xarray; binding to the control port resets normal ports.

`qrtr_sendmsg()` autobinds unbound sockets, resolves whether the destination is local, broadcast, or remote, allocates an skb with header headroom, copies payload, derives packet type for control-port sends, and calls the appropriate enqueue function. Remote enqueue prepends a v1 header, applies low/high watermark flow control, and invokes the endpoint `xmit()` callback. Receive dequeues skb payloads, returns source addresses, sends resume-TX acknowledgements when requested, and reports truncation normally through datagram semantics.

## Dependencies
Depends on Linux socket/proto APIs, xarray/radix tree/list locking, skbuffs, generic QRTR UAPI definitions, and endpoint transports through `struct qrtr_endpoint`.

## Integration Points
Exports the endpoint API used by `smd.c`, `mhi.c`, and `tun.c`. Starts/stops the name service through `qrtr_ns_init()` and `qrtr_ns_remove()` during module lifecycle. Routes control packets to `QRTR_PORT_CTRL`, including local broadcasts used by `ns.c`.

## Risks
Header parsing is strict about alignment, size, and packet types; any transport delivering malformed lengths is dropped. Flow-control wait paths depend on endpoint teardown waking waiters. Node and port lifetimes mix mutexes, spinlocks, RCU, krefs, and socket refs, so release/unregister races are sensitive. Broadcast copies can fail partway and still deliver to some nodes.

## Test/Build Signals
Build requires `CONFIG_QRTR` and QRTR UAPI headers. Runtime signals include AF_QIPCRTR create/bind/connect/send/recv, control-port registration, remote endpoint register/unregister, v1/v2 packet parse, broadcast delivery, resume-TX throttling, endpoint removal wakeups, module init/remove, and port reset on new controller binding.
