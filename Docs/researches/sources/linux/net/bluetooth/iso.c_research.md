# Research: sources/linux/net/bluetooth/iso.c

## Purpose

`iso.c` implements the Linux Bluetooth ISO socket protocol for `BTPROTO_ISO` over `PF_BLUETOOTH`. It exposes userspace `SOCK_SEQPACKET` sockets for Bluetooth LE isochronous data, covering Connected Isochronous Streams (CIS), Broadcast Isochronous Streams (BIS), and Periodic Advertising (PA) synchronization used by broadcast audio sinks and sources.

The file sits between the socket layer and the HCI ISO connection layer. Socket operations collect bind/connect/listen/accept/send/receive requests, store ISO QoS and broadcast metadata, and translate socket state changes into HCI procedures such as CIS creation, BIS creation, PA sync creation, BIG create sync, and CIS accept. HCI callbacks and receive entry points then map controller events and ISO packets back to socket wakeups and receive queues.

## Important APIs and Data Structures

The central per-HCI-link object is `struct iso_conn`. It stores the backing `struct hci_conn *hcon`, the attached socket, an RX reassembly buffer, transmit sequence number, timeout work, spinlock, and kref. `hcon->iso_data` points at this object, so lifetime handling must coordinate HCI connection teardown with socket teardown.

The per-socket protocol state is `struct iso_pinfo`, accessed through `iso_pi(sk)`. It extends `struct bt_sock` with source/destination LE addresses and types, broadcast SID and BIS list, PA sync handle, local ISO flags, `struct bt_iso_qos`, a user-QoS marker, BASE data storage, and the attached `struct iso_conn`.

Important public or lower-layer-facing functions include:

- `iso_init()` and `iso_exit()`: register/unregister the ISO proto, Bluetooth socket family, procfs/debugfs entries, and HCI callbacks.
- `iso_inited()`: exposes whether ISO socket layer initialization has completed.
- `iso_connect_ind()`: HCI-facing incoming connection/event indication filter for ISO and PA/BIG events.
- `iso_recv()`: HCI ISO ACL-equivalent receive path for ISO data packets and fragments.

Important socket-facing operations are wired in `iso_sock_ops`: `release`, `bind`, `connect`, `listen`, `accept`, `getname`, `sendmsg`, `recvmsg`, `poll`, `ioctl`, `shutdown`, `setsockopt`, and `getsockopt`.

QoS handling centers on `default_qos`, `check_io_qos()`, `check_ucast_qos()`, `check_bcast_qos()`, `iso_sock_setsockopt(BT_ISO_QOS)`, and `iso_sock_get_qos()`. Broadcast BASE data is handled by `BT_ISO_BASE` getsockopt/setsockopt and by extracting BAA service data from periodic advertising reports.

## Control Flow

Socket creation starts in `iso_sock_create()`, which accepts only `SOCK_SEQPACKET`, assigns `iso_sock_ops`, allocates a Bluetooth socket with `iso_sock_alloc()`, initializes defaults, and links it into `iso_sk_list`.

Binding is split between unicast and broadcast. `iso_sock_bind()` validates `AF_BLUETOOTH`, socket state, and LE address type, then stores the source address. If a broadcast extension is present, `iso_sock_bind_bc()` also stores destination broadcast address, destination type, SID, BIS count, and BIS indexes. Connected PA-sync sockets can be rebound through `iso_sock_rebind_bc()` to trigger PAST/BIS behavior without creating a new socket.

Connection flow branches on destination address. `iso_sock_connect()` stores the peer address and calls `iso_connect_cis()` when a concrete destination is present, or `iso_connect_bis()` when `BDADDR_ANY` is used for broadcast. CIS setup validates controller capability, user QoS, PHY fields, and ISO buffer availability, then calls either `hci_bind_cis()` for deferred setup or `hci_connect_cis()` for immediate setup. BIS setup similarly validates broadcast capability and QoS, then calls `hci_bind_bis()` or `hci_connect_bis()`. Both paths create or reuse an `iso_conn`, attach the socket with `iso_chan_add()`, update the local source address from HCI, and drive socket state toward `BT_CONNECT` or `BT_CONNECTED`.

Listening also branches by role. `iso_listen_cis()` only enforces that no duplicate listener exists for the address pair. `iso_listen_bis()` checks duplicate SID listeners, creates a PA sync through `hci_pa_create_sync()`, attaches an `iso_conn`, and later relies on HCI reports to discover BASE and BIG information. `iso_sock_accept()` waits on the parent's accept queue, grafts accepted child sockets, and has special PA-sync logic to reset the parent socket after all requested BIS indexes have been accepted.

Deferred setup uses `BT_SK_DEFER_SETUP` in `iso_sock_recvmsg()`. On `BT_CONNECT2`, a deferred CIS accept calls `iso_conn_defer_accept()` and sends `HCI_OP_LE_ACCEPT_CIS`; a deferred PA sync or connected PA parent calls `iso_conn_big_sync()` and transitions to listening for BIS children. On `BT_CONNECT`, deferred active connect resumes by calling `iso_connect_cis()`.

Transmit uses `iso_sock_sendmsg()` to copy userspace data into an skb, fragmenting through `frag_list` if needed. `iso_send_frame()` validates SDU length against QoS, prepends `hci_iso_data_hdr`, assigns `tx_sn`, records transmit timestamp metadata, and calls `hci_send_iso()` when connected.

Receive uses `iso_recv()` from HCI. It looks up `hci_conn` by handle, refs `hcon->iso_data`, decodes ISO packet boundary and timestamp flags, strips `hci_iso_data_hdr` or `hci_iso_ts_data_hdr`, stores packet status and sequence number in skb metadata, reassembles `ISO_START`/`ISO_CONT`/`ISO_END` fragments in `conn->rx_skb`, and hands complete frames to `iso_recv_frame()`. `iso_recv_frame()` queues the skb to the socket receive queue only when a socket exists and is `BT_CONNECTED`.

HCI connection confirmations enter through `iso_connect_cfm()`. LE parent-link success can trigger pending CIS creation; CIS/BIS/PA success or selected failure cases create/attach `iso_conn` and call `iso_conn_ready()`. That function either marks an already attached socket connected, or finds a listening parent, creates a child socket, copies address/QoS/BASE/sync metadata, attaches it to the `iso_conn`, sets child state, and wakes the parent accept queue.

## Dependencies

The file depends heavily on Bluetooth core and HCI internals from `<net/bluetooth/bluetooth.h>`, `<net/bluetooth/hci_core.h>`, `<net/bluetooth/iso.h>`, and local `"eir.h"`.

Key lower-layer dependencies include:

- HCI connection management: `hci_get_route()`, `hci_connect_cis()`, `hci_bind_cis()`, `hci_connect_bis()`, `hci_bind_bis()`, `hci_pa_create_sync()`, `hci_conn_big_create_sync()`, `hci_past_bis()`, `hci_conn_drop()`, `hci_conn_hold()`, and `hci_send_iso()`.
- HCI event state: `hci_recv_event_data()`, `HCI_EV_LE_PA_SYNC_ESTABLISHED`, `HCI_EV_LE_PAST_RECEIVED`, `HCI_EVT_LE_BIG_INFO_ADV_REPORT`, `HCI_EV_LE_PER_ADV_REPORT`, and HCI connection flags for PA sync and BIG sync.
- Bluetooth socket helpers: `bt_sock_alloc()`, `bt_sock_link()`, `bt_sock_unlink()`, `bt_accept_enqueue()`, `bt_accept_dequeue()`, `bt_accept_unlink()`, `bt_sock_wait_state()`, `bt_sock_recvmsg()`, `bt_sock_poll()`, and `bt_sock_ioctl()`.
- Kernel infrastructure: `kref`, `spinlock_t`, delayed work, debugfs, procfs, skb queues/fragments, user copy helpers, and socket locking.

## Integration Points

`iso_init()` registers a `struct net_proto_family` for `BTPROTO_ISO`, making this file the socket-family backend for ISO sockets. It also registers `iso_cb` with HCI so connection and disconnection confirmations route into this protocol.

HCI integrates with `iso_connect_ind()` before accepting or deferring ISO-related activity. That function uses current HCI event data to match listening sockets, store PA sync handles, assemble periodic advertising data, extract BASE service data, trigger BIG sync when appropriate, and return `HCI_LM_ACCEPT` with optional `HCI_PROTO_DEFER`.

The receive datapath is integrated by `iso_recv()`, which expects HCI ISO packet handles and packet-boundary flags. It performs protocol reassembly before handing data to the socket layer. The transmit datapath is integrated by `iso_send_frame()`, which formats socket payloads as HCI ISO data frames.

Userspace-visible integration includes socket options `BT_DEFER_SETUP`, `BT_PKT_STATUS`, `BT_PKT_SEQNUM`, `BT_ISO_QOS`, and `BT_ISO_BASE`. These options control deferred accept/connect behavior, ancillary receive metadata, QoS selection, and broadcast BASE data.

Diagnostics integrate through `/proc/net/bluetooth/iso` via `bt_procfs_init()` and a debugfs file named `iso` that prints source, destination, and socket state for each ISO socket.

## Risks

Lifetime and concurrency are the main risks. `iso_conn` is referenced from both `hci_conn->iso_data` and `iso_pinfo->conn`, while sockets are concurrently closed, accepted, disconnected, and orphaned. The file uses krefs, socket refs, `iso_conn_lock`, socket locks, and HCI device locks, but paths such as `iso_conn_del()`, `iso_sock_kill()`, and `iso_sock_disconn()` are sensitive to ordering and stale pointer hazards.

State transitions are complex for broadcast receive. PA sync, PAST, periodic advertising reports, BIG info, BIG sync success/failure, child socket creation, and parent accept-queue reset all interact through flags such as `BT_SK_PA_SYNC`, `BT_SK_BIG_SYNC`, `BT_SK_DEFER_SETUP`, and HCI connection flags. A missed flag clear or incorrect state assignment can leave user space blocked in `accept()` or unable to re-sync a BIG.

Input validation is extensive but security-sensitive. Address types, SIDs, BIS indexes, QoS fields, BASE length, ISO SDU length, and fragmented packet lengths all gate kernel memory and controller commands. Regressions in these checks can lead to malformed HCI commands, receive queue misuse, or out-of-bounds assumptions in broadcast metadata.

Fragment reassembly is fragile by nature. `iso_recv()` must handle unexpected starts, continuations, oversized fragments, timestamped headers, and skb ownership transfer. Incorrect ownership handling can leak or double-free skbs; incorrect `rx_len` updates can corrupt the next packet.

There is also a likely review point in broadcast QoS validation: when `qos->bcast.timeout` is zero, `check_bcast_qos()` assigns `BT_ISO_SYNC_TIMEOUT` to `qos->bcast.sync_timeout` rather than to `qos->bcast.timeout`. This may be intentional fallback coupling, but it reads like a field typo and should be treated carefully in future edits.

## Test and Build Signals

Compile coverage comes from the Bluetooth stack build with ISO enabled, including headers for `struct sockaddr_iso`, `struct bt_iso_qos`, and HCI ISO helpers. `BUILD_BUG_ON(sizeof(struct sockaddr_iso) > sizeof(struct sockaddr))` is an explicit compile-time ABI guard in `iso_init()`.

Runtime smoke signals include successful `iso_init()` registration, the `BT_INFO("ISO socket layer initialized")` log, a populated `/proc/net/bluetooth/iso`, and optional debugfs output under `bt_debugfs/iso`.

Functional tests should exercise:

- ISO socket create/bind/connect/send/recv/release for CIS.
- Deferred setup for active CIS connect and passive CIS accept.
- Broadcast source BIS connect/bind paths with QoS and BASE.
- Broadcast sink PA sync, BASE extraction, BIG info handling, BIG create sync, accept of multiple BIS sockets, and rebind/PAST behavior.
- Error paths for invalid QoS, invalid BIS indexes, invalid SID, unsupported controller capability, malformed ISO fragments, and HCI connection failures.

Useful build and static-analysis signals are absence of lockdep complaints in socket/HCI locking paths, no refcount warnings around `iso_conn` and accepted sockets, and no skb leak/double-free reports in fragmented ISO receive tests.
