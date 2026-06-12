# Research: sources/linux/fs/ocfs2/cluster/tcp_internal.h

## Purpose
`tcp_internal.h` holds private O2CB TCP transport protocol constants and internal state structures used by `tcp.c` and debug code. It separates public transport API from implementation details such as handshake format, per-node state, per-socket state, registered handler metadata, and status wait tracking.

## Important APIs/Data Structures
- Message magic constants distinguish normal messages, status replies, keepalive requests, and keepalive responses.
- `O2NET_PROTOCOL_VERSION` is the inter-node protocol version. Version comments document historical locking/protocol changes and note that filesystem locking version negotiation was split out at version 11.
- `struct o2net_handshake` carries protocol version, connector id, heartbeat timeout, idle timeout, keepalive delay, and reconnect delay.
- `struct o2net_node` tracks one peer: socket container pointer, validity bit, persistent error, timeout flag, status wait `idr`, status list, waitqueue, and delayed connect/quorum work.
- `struct o2net_sock_container` owns a socket, node reference, receive page state, work items, idle timer, keepalive work, callback originals, send mutex, debug/stat fields, and kref lifecycle.
- `struct o2net_msg_handler` stores handler registry rb-node, type/key, max payload length, callback data, post-callback, kref, and unregister list link.
- `struct o2net_status_wait` represents a pending synchronous send waiting for a status reply.

## Control Flow
- `tcp.c` creates an `o2net_sock_container` for outgoing connects or accepted sockets. It uses the receive page offset to move from handshake reception to message header and payload parsing.
- `o2net_node` state gates transmitters: they sleep on `nn_sc_wq` until a valid socket or persistent error is visible.
- Status waits are inserted into `nn_status_idr` before sending; inbound status magic messages find and wake them by message number.
- Handlers are looked up by `(msg_type, key)`, krefed for dispatch, and later released after post-processing.
- Idle timeout and keepalive work are per-socket, while reconnect expiration and quorum still-up decisions are per-node.

## Dependencies
- Relies on kernel primitives: kref, workqueue, delayed work, timers, waitqueues, idr, list/rb-tree nodes, spinlock, mutex, socket, page, and atomics.
- Uses cluster heartbeat constants (`o2hb_dead_threshold`, `O2HB_REGION_TIMEOUT_MS`) for quorum delay calculation.
- Shares public callback typedefs and message status definitions with `tcp.h`.

## Integration Points
- The DLM and other cluster message users do not include this private state directly; they interact through `tcp.h`.
- Debugfs netdebug code can inspect `struct o2net_send_tracking` and `struct o2net_sock_container` when `CONFIG_DEBUG_FS` is enabled.
- Quorum timing depends on `O2NET_QUORUM_DELAY_MS`, which derives from heartbeat timeout behavior.

## Risks
- Handshake fields are compatibility-critical. Any version or timeout field change must be coordinated with `tcp.c` validation and remote nodes.
- The lifetime comments around `sc_*_work`, socket callbacks, and shutdown are important; violating the kref/workqueue assumptions can create UAF or leaked sockets.
- `nn_persistent_error`, `nn_sc_valid`, and outstanding status waiters must be updated under `nn_lock` to prevent stalled senders or double completions.
- Debug/stat conditional fields change structure layout and must remain consistent with users compiled under those configs.

## Test/Build Signals
- Builds with and without `CONFIG_DEBUG_FS` and `CONFIG_OCFS2_FS_STATS` exercise different structure members and helper expectations.
- Transport tests should force failed handshake, idle timeout, reconnect expiration, and pending status waiter completion on disconnect.
- Static review should check that every queued work item holds and drops an `sc_kref` as described by the structure comments.
