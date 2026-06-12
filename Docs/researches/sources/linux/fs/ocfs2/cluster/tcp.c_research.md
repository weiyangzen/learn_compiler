# Research: sources/linux/fs/ocfs2/cluster/tcp.c

## Purpose
`tcp.c` implements the O2CB cluster transport for OCFS2 over kernel TCP sockets. It owns node-to-node socket setup, protocol handshakes, message framing, synchronous request/status replies, registered message handler dispatch, keepalive/idle timeout handling, heartbeat-driven reconnects, and listening socket lifecycle.

## Important APIs/Data Structures
- Public APIs exported from this file include `o2net_send_message()`, `o2net_send_message_vec()`, `o2net_register_handler()`, `o2net_unregister_handler_list()`, `o2net_fill_node_map()`, `o2net_num_connected_peers()`, heartbeat callback registration, listen start/stop, and module init/exit.
- `o2net_nodes[O2NM_MAX_NODES]` stores one `struct o2net_node` per cluster node. Each node tracks the active `struct o2net_sock_container`, connection validity, persistent transmit error, outstanding status waiters in an `idr`, delayed reconnect/timeout work, and a waitqueue used by transmitters.
- The handler registry is an rb-tree keyed by `(msg_type, key)` protected by `o2net_handler_lock`; each `struct o2net_msg_handler` has a kref because unregister can race with dispatch.
- `struct o2net_status_wait` maps a sent message number to a waitqueue and returned system/user status.
- Global socket state includes `o2net_wq`, `o2net_listen_sock`, `o2net_listen_work`, shared handshake/keepalive messages, and `o2net_connected_peers`.

## Control Flow
- Initialization (`o2net_init`) initializes quorum/debugfs, allocates one folio for the static handshake and keepalive messages, seeds protocol version/connector id, and initializes every `o2net_node` with delayed work and default `-ENOTCONN`.
- Listening starts through `o2net_start_listening()`, which creates an ordered reclaim-safe workqueue and opens a TCP listening socket with `o2net_listen_data_ready` installed as the callback. `o2net_accept_many()` drains queued accepts through `o2net_accept_one()`.
- Connections are asymmetric: the higher numbered node initiates `o2net_start_connect()` and the lower numbered node accepts. Both sides send `struct o2net_handshake`; `o2net_check_handshake()` validates protocol version and timeout settings before setting `nn_sc_valid`.
- `o2net_send_message_vec()` waits until the target node has a valid socket or persistent error, allocates a header and status waiter, sends header plus caller kvecs under `sc_send_lock`, then blocks until a status magic response completes the waiter.
- Receive work (`o2net_rx_until_empty`) repeatedly calls `o2net_advance_rx()`, which first completes the handshake, then accumulates an `o2net_msg` header and payload in the socket container page. Complete messages go to `o2net_process_message()`.
- `o2net_process_message()` handles status replies, keepalive requests/responses, validates normal message magic and payload size, looks up the registered handler, calls it, sends a status response, and invokes an optional post-handler.
- Shutdown flows through `o2net_set_nn_state()`, `o2net_ensure_shutdown()`, and `o2net_shutdown_sc()`, detaching socket callbacks, cancelling timers, completing outstanding waiters with `O2NET_ERR_DIED`, and scheduling reconnect or quorum work as needed.

## Dependencies
- Kernel socket APIs: `sock_create`, `kernel_sendmsg`, `sock_recvmsg`, callbacks on `struct sock`, TCP nodelay, and TCP user timeout.
- Cluster services: heartbeat (`heartbeat.h`), node manager (`nodemanager.h`), quorum (`quorum.h`), and mask logging.
- Internal protocol definitions from `tcp_internal.h` and public message structures from `tcp.h`.
- Kernel concurrency primitives: ordered workqueues, delayed work, timers, waitqueues, spinlocks, rwlocks, krefs, idr, rb-tree, atomics, folios/pages, and `memalloc_nofs_save()`.

## Integration Points
- DLM and other cluster subsystems register message handlers by `(msg_type, key)` and send synchronous messages through the exported o2net APIs.
- Heartbeat callbacks drive connection eligibility: node-up clears persistent errors and queues connection attempts, while node-down disconnects peers and suppresses reconnects until heartbeat returns.
- Quorum is notified by connection up/down and idle timeout paths using `o2quo_conn_up()`, `o2quo_conn_err()`, `o2quo_hb_up()`, `o2quo_hb_down()`, and `o2quo_hb_still_up()`.
- Debugfs/statistics hooks are conditional and record send, receive, socket timing, and handler runtime data when enabled.

## Risks
- The transmit API is synchronous and can block waiting for socket timeout or remote handler status, so callers must avoid contexts where blocking or memory reclaim recursion is unsafe.
- Correctness depends on identical protocol version, heartbeat timeout, idle timeout, and keepalive settings on all nodes; mismatch causes forced disconnect to avoid split-brain/corruption.
- Socket callback teardown is race-prone; krefs, callback locks, and workqueue ordering are central to preventing use-after-free.
- `o2net_set_nn_state()` coordinates connection state, outstanding waiters, reconnect scheduling, and quorum decisions. Small ordering changes could create missed wakeups or false fencing.
- Payload handling assumes `O2NET_MAX_PAYLOAD_BYTES` and a single page receive buffer; handler `max_len` is the main protection against oversized data reaching subsystem code.

## Test/Build Signals
- The file exports symbols used by other OCFS2 cluster/DLM code, so missing prototypes or signature drift should surface at kernel build/link time.
- `CONFIG_DEBUG_FS` and `CONFIG_OCFS2_FS_STATS` alter fields and helper behavior, so both debug/stat and non-debug builds are meaningful coverage points.
- Functional validation should include handler registration/unregistration, normal request/status exchange, bad magic/overflow disconnects, handshake version/timeout mismatch, keepalive idle recovery, reconnect after heartbeat up, disconnect after heartbeat down, and concurrent stop-listening teardown.
