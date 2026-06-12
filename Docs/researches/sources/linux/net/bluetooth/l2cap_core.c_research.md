# Research: sources/linux/net/bluetooth/l2cap_core.c

## Purpose

`l2cap_core.c` implements the core Linux Bluetooth L2CAP protocol machinery. It manages L2CAP channels over HCI ACL and LE connections, performs signaling command negotiation, handles BR/EDR and LE connection-oriented channels, LE credit-based and enhanced credit-based channels, fixed channels, connectionless traffic, ERTM/streaming reliability modes, ACL fragmentation reassembly, security transitions, and HCI connection callbacks.

The file is not the userspace socket wrapper itself; instead it provides the shared channel and connection engine used by Bluetooth socket code and other kernel Bluetooth users. It exports channel creation, binding, connection, send, close, reconfigure, reference, and user-registration helpers.

## Important APIs and Data Structures

The primary data structures are `struct l2cap_conn` and `struct l2cap_chan`, both defined in Bluetooth headers and managed here. `l2cap_conn` is per HCI ACL/LE connection and is stored in `hcon->l2cap_data`. It owns an HCI channel, channel list, connection lock, feature mask negotiation state, signaling identifier allocator, receive reassembly buffer, pending receive queue, timers, and registered external users. `l2cap_chan` is a logical L2CAP channel with SCID/DCID, PSM, mode, security level, MTU/MPS values, ERTM sequence state, LE credit state, timers, socket/user callbacks, and list nodes.

Global state includes:

- `chan_list` and `chan_list_lock`: global channel registry used to find listening channels and debug state.
- `disable_ertm`: module parameter that disables ERTM and streaming feature use.
- `enable_ecred`: module parameter controlling LE enhanced credit-based mode.
- `l2cap_feat_mask`: base local L2CAP feature mask.

Important exported APIs include:

- `l2cap_chan_create()`, `l2cap_chan_set_defaults()`, `l2cap_chan_hold()`, `l2cap_chan_hold_unless_zero()`, and `l2cap_chan_put()`.
- `l2cap_add_psm()` and `l2cap_add_scid()` for listener/channel registration.
- `l2cap_chan_add()`, `l2cap_chan_del()`, `l2cap_chan_close()`, and `l2cap_chan_list()`.
- `l2cap_chan_check_security()`, `l2cap_chan_connect()`, `l2cap_chan_send()`, `l2cap_chan_reconfigure()`, `l2cap_chan_busy()`, and `l2cap_chan_rx_avail()`.
- `l2cap_register_user()` and `l2cap_unregister_user()` for non-socket users of a connection.
- HCI-facing APIs: `l2cap_connect_ind()`, `l2cap_disconn_ind()`, and `l2cap_recv_acldata()`.
- Module lifecycle: `l2cap_init()` and `l2cap_exit()`.

Callbacks in `chan->ops` are critical integration hooks: channel users provide allocation, receive, state change, ready, close, teardown, suspend/resume, defer, filter, shutdown, and peer PID behavior.

## Control Flow

Channel setup starts with `l2cap_chan_create()`, which allocates a channel, initializes queues/timers/locks/kref, places it on the global channel list, and starts in `BT_OPEN`. `l2cap_chan_set_defaults()` establishes retransmission, monitor, security, FCS, window, and force-active defaults. Listeners acquire PSMs via `l2cap_add_psm()` or fixed CIDs via `l2cap_add_scid()`.

Outgoing connection setup is driven by `l2cap_chan_connect()`. It resolves an HCI route, validates PSM/CID/mode, opens an LE or ACL HCI connection, creates or reuses an `l2cap_conn`, attaches the channel, moves it to `BT_CONNECT`, schedules the channel timer, and, if the HCI link is already connected, starts L2CAP signaling immediately. BR/EDR connection-oriented channels wait for feature-mask information before sending `L2CAP_CONN_REQ`; LE credit-based channels use `L2CAP_LE_CONN_REQ` or `L2CAP_ECRED_CONN_REQ`.

Incoming ACL/LE link confirmation enters `l2cap_connect_cfm()`. On success it creates `l2cap_conn`, creates child channels for matching fixed-channel listeners, and calls `l2cap_conn_ready()`. For ACL links, `l2cap_request_info()` negotiates feature and fixed-channel support. For LE links, `l2cap_le_conn_ready()` may trigger pairing or connection parameter update and starts LE channel setup.

BR/EDR signaling is handled in `l2cap_sig_channel()` and dispatched by `l2cap_bredr_sig_cmd()`. It supports command reject, connection request/response, configuration request/response, disconnect request/response, echo, and information request/response. `l2cap_connect()` handles incoming BR/EDR connection requests by finding a listening PSM, checking link security and key size, validating SCID, creating a child channel, and sending pending/success/reject responses. Configuration is negotiated through `l2cap_build_conf_req()`, `l2cap_parse_conf_req()`, `l2cap_parse_conf_rsp()`, and `l2cap_config_req()`/`l2cap_config_rsp()`.

LE signaling is handled in `l2cap_le_sig_channel()` and dispatched by `l2cap_le_sig_cmd()`. It supports connection parameter updates, LE credit-based connection requests/responses, LE credits, enhanced credit-based multi-channel connection/reconfiguration, and disconnect. LE credit channels initialize credits through `l2cap_le_flowctl_init()` or `l2cap_ecred_init()`, send data while `tx_credits` remain, and replenish receive credits through `l2cap_chan_le_send_credits()`.

Sending user data enters `l2cap_chan_send()`. Connectionless and basic modes build one L2CAP PDU through `l2cap_create_connless_pdu()` or `l2cap_create_basic_pdu()`. LE credit and enhanced credit modes segment SDUs by remote MPS through `l2cap_segment_le_sdu()`, enqueue them, and send while credits allow. ERTM and streaming segment with `l2cap_segment_sdu()`; streaming sends immediately through `l2cap_streaming_send()`, while ERTM feeds the transmit state machine through `l2cap_tx()`.

ERTM transmit state is split between `L2CAP_TX_STATE_XMIT` and `L2CAP_TX_STATE_WAIT_F`, with timers feeding `L2CAP_EV_RETRANS_TO` and `L2CAP_EV_MONITOR_TO`. The code maintains `next_tx_seq`, `expected_ack_seq`, `unacked_frames`, retransmission lists, SREJ lists, remote/local busy bits, and ack timers. Receive-side ERTM state is split among `L2CAP_RX_STATE_RECV`, `L2CAP_RX_STATE_SREJ_SENT`, `L2CAP_RX_STATE_WAIT_P`, and `L2CAP_RX_STATE_WAIT_F`; `l2cap_data_rcv()` unpacks control fields, validates FCS/MPS/F-bit/P-bit rules, classifies sequence numbers, reassembles SDUs, sends RR/RNR/REJ/SREJ frames, and disconnects on protocol violations.

ACL data receive enters `l2cap_recv_acldata()`. It looks up or creates the `l2cap_conn`, handles ACL packet boundary flags, reassembles fragmented L2CAP frames in `conn->rx_skb`, marks reliability loss on malformed fragments, and passes complete frames to `l2cap_recv_frame()`. `l2cap_recv_frame()` validates L2CAP length, queues frames while the HCI link is not yet connected, rejects blocked LE peers, and dispatches by CID to signaling, connectionless, LE signaling, or data-channel handling.

Teardown starts from channel close, HCI disconnect, timers, or protocol errors. `l2cap_chan_close()` decides whether to send disconnect signaling, reject a pending incoming connect, or delete immediately. `l2cap_conn_del()` cancels timers/work, purges pending RX, unregisters users, closes all channels, deletes the HCI channel, clears `hcon->l2cap_data`, and drops the connection reference.

## Dependencies

The file depends on Linux kernel networking and Bluetooth infrastructure:

- HCI core: `hci_connect_acl()`, `hci_connect_le()`, `hci_connect_le_scan()`, `hci_chan_create()`, `hci_send_acl()`, `hci_conn_security()`, `hci_conn_check_link_mode()`, `hci_le_conn_update()`, connection flags, roles, address types, and reject lists.
- SMP/security: `smp_conn_security()` and `smp_sufficient_security()` for LE security decisions.
- Bluetooth socket/channel headers: `bluetooth.h`, `hci_core.h`, `l2cap.h`, and `smp.h`.
- Kernel primitives: krefs, mutexes, rwlocks, delayed work, workqueues, IDA identifier allocation, skb queues/fragments, crc16, debugfs, module parameters, and user-copy iterator helpers.

The implementation assumes helper macros and inline functions from L2CAP headers for sequence arithmetic, timer management, state names, mode constants, command structs, CIDs, PSM ranges, feature flags, and channel operation contracts.

## Integration Points

HCI integration is through `l2cap_cb`, registered by `l2cap_init()`, with callbacks for connection confirmation, disconnection confirmation, and security confirmation. `l2cap_recv_acldata()` is the HCI ACL data ingress point for complete and fragmented ACL packets. `l2cap_connect_ind()` supplies link policy bits for incoming ACL connection indications based on listening channels.

Socket-layer integration is through exported channel APIs and `chan->ops`. L2CAP socket code creates channels, assigns callbacks, binds PSMs, calls `l2cap_chan_connect()` for outgoing connects, calls `l2cap_chan_send()` for payload transmission, and receives state/data notifications through operations such as `ready`, `recv`, `state_change`, `suspend`, `resume`, `defer`, `close`, and `teardown`.

Fixed-channel integration uses global fixed listeners. When an HCI connection becomes ready, `l2cap_connect_cfm()` finds matching fixed-channel listeners and creates per-connection child channels unless a client channel already owns that CID.

External kernel users can attach to an `l2cap_conn` through `l2cap_register_user()`. The file guarantees `user->probe()` and `user->remove()` run under `conn->lock` while the underlying HCI channel remains valid.

Diagnostics integrate through debugfs file `l2cap`, which reports addresses, address types, state, PSM, SCID, DCID, MTUs, security level, and mode for global channels. Module parameters expose runtime feature control for ERTM and ECRED.

## Risks

Concurrency and lifetime are high-risk areas. Channels live on both a global list and per-connection list, have their own krefs and locks, and are manipulated under combinations of `chan_list_lock`, `conn->lock`, and `chan->lock`. HCI disconnect, delayed timers, socket close paths, and receive work can all race with channel deletion. The code carefully uses holds and lock ordering, but small changes can introduce use-after-free or deadlock bugs.

Protocol parsing is security-sensitive. Signaling command lengths, configuration option lengths, dynamic CID ranges, PSM validity, LE MTU/MPS minima, ECRED flexible-array counts, ACL fragment lengths, and FCS checks all protect kernel memory and protocol state. Any weakening of these checks can turn remote packets into memory corruption, resource leaks, or inconsistent channels.

ERTM is especially complex. Sequence classification, SREJ/REJ behavior, retransmission lists, local/remote busy transitions, F-bit/P-bit validation, and timer behavior interact tightly. The code contains comments about double-poll edge cases and stores local copies of control metadata before receive callbacks because callbacks can free skb memory. ERTM changes need targeted tests for out-of-order, duplicate, retransmitted, and wraparound frames.

LE credit accounting is another sensitive area. Credit overflow is checked against `LE_FLOWCTL_MAX_CREDITS`, receive credits are derived from available socket buffer space, and ECRED may batch multiple channels under one ident. Bugs here can stall transmission, overrun receiver buffers, or desynchronize multi-channel setup.

Security transitions can be subtle. BR/EDR and LE use different security functions, key-size enforcement is conditional on encryption, and pending channels may wait for authentication, encryption, authorization, or feature information. Incorrect state handling can accept channels with insufficient security or leave legitimate channels timing out.

## Test and Build Signals

Build signals include successful compilation of exported L2CAP APIs, module parameters, debugfs support, and integration with `l2cap_init_sockets()`/`l2cap_cleanup_sockets()`. Feature toggles should compile and run with both `disable_ertm` and `enable_ecred` values.

Runtime smoke signals include HCI callback registration, creation of the `l2cap` debugfs file when Bluetooth debugfs is available, successful fixed-channel setup on ACL/LE connect, and clean teardown without kref, lockdep, workqueue, or skb leak warnings.

Functional tests should cover:

- BR/EDR connection-oriented connect, config negotiation, data send/receive, and disconnect.
- LE credit-based connect, data segmentation, credit depletion, credit replenishment, and disconnect.
- Enhanced credit-based multi-channel connect and reconfiguration with `enable_ecred`.
- Fixed channels created from listeners on new HCI connections.
- Connectionless traffic on `L2CAP_CID_CONN_LESS`.
- ERTM and streaming segmentation/reassembly, retransmission, SREJ/REJ recovery, busy handling, monitor/retransmit/ack timers, and invalid sequence disconnects.
- ACL fragmentation edge cases: start smaller than L2CAP length, continuation without start, oversized start or continuation, truncated signaling commands, and pending RX before HCI connected.
- Security paths for insufficient authentication, encryption, key size, deferred authorization, and security confirmation retry.

Good negative-test signals are correct command rejects for malformed signaling, no double-free when receive callbacks consume skbs, no channel leaks after HCI disconnect, and stable behavior when remote devices send unsupported modes or invalid CIDs.
