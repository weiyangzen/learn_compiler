# Research: sources/linux/net/qrtr/ns.c

## Purpose
Implements the in-kernel QRTR nameservice/controller. It tracks advertised services per node, manages lookup subscriptions, exchanges control packets over a QRTR control socket, and announces service/client lifecycle changes.

## Important APIs/Data Structures
- Global `qrtr_ns` stores the kernel QRTR socket, broadcast address, lookup list, ordered workqueue, saved data-ready callback, and local node id.
- `struct qrtr_node` stores a node id and xarray of servers indexed by port.
- `struct qrtr_server` records service, instance, node, and port.
- `struct qrtr_lookup` records a client lookup subscription and target address.
- `qrtr_ns_init()` and `qrtr_ns_remove()` manage the service lifecycle.

## Control Flow
Init creates a kernel AF_QIPCRTR datagram socket, allocates an ordered workqueue, replaces the socket `sk_data_ready` callback, binds to `QRTR_PORT_CTRL`, records the local node, and broadcasts HELLO. The custom data-ready callback queues `qrtr_ns_worker()`, which drains control messages with `kernel_recvmsg(MSG_DONTWAIT)`.

The worker decodes `qrtr_ctrl_pkt::cmd` and dispatches HELLO, BYE, NEW_SERVER, DEL_SERVER, DEL_CLIENT, NEW_LOOKUP, and DEL_LOOKUP. Server additions create or replace a port entry under the node xarray, broadcast local service additions, and notify matching lookup subscribers. Deletions remove entries and notify observers. Client deletion also removes lookups belonging to the client and tells local servers. BYE removes all servers for the remote node and notifies local servers. New lookup accepts only local observers, stores the subscription, sends matching existing servers, then sends an empty end-of-list notification.

## Dependencies
Depends on AF_QIPCRTR sockets from `af_qrtr.c`, QRTR UAPI control packet layouts, xarrays, workqueues, tracepoints, kernel send/recvmsg, and module reference accounting.

## Integration Points
Called by the QRTR core module init/remove. Communicates exclusively through the QRTR control port, so normal socket routing delivers its control packets to local and remote endpoints. Tracepoints expose message and service events.

## Risks
The global state is not obviously protected by a single lock around all server/lookup mutations, relying instead on ordered worker serialization for received control traffic. Hard caps on nodes, servers, and lookups prevent unbounded growth but can reject legitimate larger systems. Spoof checks exist for DEL_CLIENT and local DEL_SERVER but control-plane trust remains important. The module reference workaround around the kernel socket is delicate.

## Test/Build Signals
Build requires `CONFIG_QRTR` and trace event definitions. Runtime signals include controller bind to `QRTR_PORT_CTRL`, HELLO/BYE exchange, local server add/delete broadcasts, lookup add/delete and end-of-list notification, cap enforcement, callback restoration on failure/remove, workqueue drain on module unload, and tracepoint emission.
