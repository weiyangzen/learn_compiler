# Research: sources/linux/net/bluetooth/l2cap_sock.c

## Purpose

`l2cap_sock.c` implements the PF_BLUETOOTH/BTPROTO_L2CAP socket layer. It adapts Linux socket operations (`bind`, `connect`, `listen`, `accept`, `sendmsg`, `recvmsg`, `shutdown`, socket options, and registration) to the Bluetooth L2CAP channel core.

The file owns the socket-facing lifecycle for BR/EDR L2CAP, LE credit-based channels, fixed channels such as ATT, connectionless datagrams, raw L2CAP sockets, and stream/seqpacket connection-oriented sockets. It also bridges L2CAP core callbacks back into `struct sock` state changes, receive queues, accept queues, security setup, and shutdown behavior.

## Important APIs/Data Structures

- `l2cap_sk_list` is the global `bt_sock_list` used for L2CAP procfs visibility and socket tracking.
- `struct l2cap_pinfo` is the per-socket private area allocated by `l2cap_proto`; this file uses it primarily through `l2cap_pi(sk)->chan` and the `rx_busy` list.
- `struct l2cap_chan` is the L2CAP core channel object backing every socket. Important fields touched here include `chan_type`, `state`, `mode`, `src`, `dst`, `src_type`, `dst_type`, `psm`, `scid`, `dcid`, `imtu`, `omtu`, `mps`, security fields, flow-control credits, flags, callbacks, and `data`.
- Public/socket entry points are installed in `l2cap_sock_ops`: `l2cap_sock_release()`, `bind()`, `connect()`, `listen()`, `accept()`, `getname()`, `sendmsg()`, `recvmsg()`, `shutdown()`, `setsockopt()`, and `getsockopt()`.
- `l2cap_sock_family_ops.create` points to `l2cap_sock_create()`, which validates socket type and capability, allocates the Bluetooth socket, creates an L2CAP channel, initializes defaults, and links the socket into `l2cap_sk_list`.
- `l2cap_chan_ops` is the callback table handed to the L2CAP core. It maps incoming channels, received packets, close/teardown, state transitions, readiness, deferred setup, suspend/resume, shutdown, timeout queries, skb allocation, and filtering back to socket behavior.
- Option helpers include `l2cap_sock_getsockopt_old()`, `l2cap_sock_setsockopt_old()`, `l2cap_sock_getsockopt()`, `l2cap_sock_setsockopt()`, `l2cap_get_mode()`, `l2cap_set_mode()`, and `l2cap_valid_mtu()`.
- Registration APIs are `l2cap_init_sockets()` and `l2cap_cleanup_sockets()`.
- `l2cap_is_socket()` is exported so other Bluetooth code can identify sockets using these L2CAP proto ops.

## Control Flow

Socket creation starts in `l2cap_sock_create()`. The function accepts only `SOCK_SEQPACKET`, `SOCK_STREAM`, `SOCK_DGRAM`, and `SOCK_RAW`, requires `CAP_NET_RAW` for non-kernel raw sockets, assigns `l2cap_sock_ops`, allocates the `struct sock` and channel in `l2cap_sock_alloc()`, initializes channel defaults in `l2cap_sock_init()`, and links the socket into the Bluetooth socket list.

Binding validates the Bluetooth address family, address type, and mutually exclusive PSM/CID fields. `l2cap_sock_bind()` enforces BR/EDR and LE PSM ranges and capabilities, copies the local address into `chan->src`, adds either an SCID or PSM to the L2CAP core, adjusts security defaults for SDP/RFCOMM/raw channels, requests HCI connection holding for fixed channels, defaults LE PSM sockets to LE flow control unless ECRED was selected, and moves the socket/channel to `BT_BOUND`.

Connecting follows similar address validation, including compatibility repair for old ATT userspace that bound with `BDADDR_BREDR`. `l2cap_sock_connect()` rejects local/remote address-type conflicts, defaults LE PSM sockets to LE flow control where needed, calls `l2cap_chan_connect()`, and then waits for `BT_CONNECTED` with the socket send timeout or nonblocking timeout.

Listening requires a bound stream or seqpacket socket and a supported L2CAP mode. Basic and LE flow-control modes are accepted directly, ECRED requires `enable_ecred`, and ERTM/streaming are rejected if ERTM is disabled. The listener backlog is set, the channel nesting level is marked as a parent, and state moves to `BT_LISTEN`.

Accept waits on the parent socket sleep queue, repeatedly dequeues children from the Bluetooth accept queue with `bt_accept_dequeue()`, handles nonblocking and signal interruption, and marks the accepted socket as `SS_CONNECTED`. Incoming child channels are created by `l2cap_sock_new_connection_cb()`, which checks backlog, allocates a child socket, clones listener channel settings through `l2cap_sock_init(sk, parent)`, and enqueues it.

Send path checks pending socket errors, rejects `MSG_OOB`, requires `BT_CONNECTED`, processes control messages into `sockcm_cookie`, waits for socket readiness, then locks the channel and delegates payload transmission to `l2cap_chan_send()`.

Receive path handles `MSG_ERRQUEUE`, deferred setup handshakes, normal stream/datagram receive, and flow-control feedback. For deferred setup, `l2cap_sock_recvmsg()` transitions from `BT_CONNECT2` to the appropriate connected/config state and sends the deferred L2CAP response. After receiving in ERTM, LE flow-control, or ECRED modes, it republishes receive availability, attempts to move queued `rx_busy` skbs into the socket receive queue, and clears local busy once receive memory drops below half full.

Shutdown and release are careful about reference and lock ordering. `l2cap_sock_shutdown()` optionally waits for outstanding ERTM ACKs, sets shutdown bits, pins the channel and connection, closes the L2CAP channel under the established `conn->lock` then `chan->lock` order, and honors linger. `l2cap_sock_release()` cleans unaccepted children, unlinks the socket, shuts it down, orphans it, and kills the socket if it is zapped and no longer attached.

Callback flow reverses control from the L2CAP core into sockets. Receive callbacks queue skbs or hold them on `rx_busy` when flow-controlled receive buffers are full. Teardown maps channel errors to socket errors and wakes either the parent accept queue or the socket state waiters. Ready, defer, resume, suspend, close, skb allocation, and filter callbacks keep socket state, wait queues, and memory ownership synchronized with the core channel.

## Dependencies

- `<net/bluetooth/bluetooth.h>` supplies Bluetooth socket helpers, address types, logging, socket lists, procfs hooks, and common socket operations.
- `<net/bluetooth/hci_core.h>` supplies HCI connection state, PHY operations, link capability checks, and HCI-level security/connection data.
- `<net/bluetooth/l2cap.h>` supplies L2CAP channel structures, modes, PSM/CID constants, channel operations, connection helpers, timers, and state flags.
- `"smp.h"` supplies LE security setup via `smp_conn_security()`.
- Linux socket infrastructure provides `struct proto_ops`, `struct net_proto_family`, wait queues, `sockptr_t`, control messages, filters, skb queues, shutdown semantics, capabilities, and locking.

## Integration Points

- `l2cap_init_sockets()` registers the L2CAP proto object with `proto_register()`, registers BTPROTO_L2CAP with the Bluetooth socket layer through `bt_sock_register()`, and exposes socket state through `bt_procfs_init()`.
- `l2cap_cleanup_sockets()` tears down procfs, unregisters the Bluetooth protocol, and unregisters the proto object.
- The L2CAP core owns actual channel signaling and data transport; this file supplies `l2cap_chan_ops` so core events can allocate sockets, queue data, wake accept/connect/read/write waiters, and report errors.
- The HCI layer is reached for link handles, device class, PHY get/set, security level, key size, no-flush capability, and link state.
- Security integration includes capability checks for privileged PSMs/raw sockets, socket security cloning on accepted children, `BT_SECURITY` option handling, L2CAP channel security checks, and SMP security escalation for ATT.
- Userspace ABI integration is through `sockaddr_l2`, legacy `SOL_L2CAP` options (`L2CAP_OPTIONS`, `L2CAP_LM`, `L2CAP_CONNINFO`), modern `SOL_BLUETOOTH` options (`BT_SECURITY`, `BT_DEFER_SETUP`, `BT_FLUSHABLE`, `BT_POWER`, `BT_SNDMTU`, `BT_RCVMTU`, `BT_PHY`, `BT_MODE`), and normal socket syscalls.

## Risks

- Lock ordering is delicate. Listener cleanup explicitly avoids taking `conn->lock` under a parent socket lock because the established order is connection lock, channel lock, then socket lock.
- Socket/channel lifetime requires paired references across callbacks, release, teardown, and orphan killing. Incorrect changes around `SOCK_ZAPPED`, `SOCK_DEAD`, `chan->data`, `l2cap_chan_hold_unless_zero()`, or accept queue references can produce use-after-free or double-put bugs.
- Address-type compatibility paths for ATT are intentionally narrow. Broadening them can allow invalid BR/EDR-versus-LE combinations or break old userspace behavior.
- Mode selection is constrained by transport and feature flags. ECRED depends on `enable_ecred`; ERTM/streaming depend on `disable_ertm`; LE and BR/EDR modes are not interchangeable.
- Receive backpressure for ERTM/LE/ECRED depends on `rx_busy`, `l2cap_publish_rx_avail()`, and `l2cap_chan_busy()`. Dropping an skb that has already been acknowledged, or failing to clear local busy, can stall or corrupt data flow.
- Several getsockopt/setsockopt paths copy data to or from userspace while holding the socket lock. Length validation, legacy ABI behavior, and partial copies must be preserved.
- Shutdown waits for ERTM ACKs with timeouts and signal handling. Changes can regress blocking semantics, linger behavior, or close ordering.

## Test/Build Signals

- `BUILD_BUG_ON(sizeof(struct sockaddr_l2) > sizeof(struct sockaddr))` catches ABI size assumptions at build time.
- Socket registration failures are reported by `BT_ERR()` during `l2cap_init_sockets()`, and successful initialization logs `BT_INFO("L2CAP socket layer initialized")`.
- Capability and validation tests should cover raw socket creation, privileged and dynamic PSM binding, LE-only ATT fixed CID binding, invalid PSM/CID combinations, and invalid address types.
- Functional signals include bind/connect/listen/accept coverage for BR/EDR, LE CoC, ECRED when enabled, ATT deferred setup, connectionless datagrams, and raw sockets.
- Option tests should cover legacy `SOL_L2CAP` behavior, LE MTU options, `BT_SECURITY` transitions, `BT_DEFER_SETUP`, `BT_PHY`, and `BT_MODE` with and without ECRED support.
- Stress tests should exercise release while children are queued, remote teardown during accept, receive-buffer exhaustion in ERTM/LE/ECRED, socket filters, blocking and nonblocking connect/accept/recv, signal interruption, and lingered shutdown.
