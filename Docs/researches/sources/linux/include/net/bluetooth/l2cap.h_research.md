# Research: sources/linux/include/net/bluetooth/l2cap.h

## Purpose

This header defines the Logical Link Control and Adaptation Protocol (L2CAP) kernel contract. It covers socket addresses/options, signaling command formats, channel identifiers, configuration options, enhanced retransmission and credit-based modes, channel/connection runtime state, operation callbacks, timers, sequence helpers, and public L2CAP APIs.

## Important APIs/Data Structures

Important wire structs include `l2cap_hdr`, `l2cap_cmd_hdr`, connection/config/disconnection/info/update requests and responses, LE credit and enhanced credit connection/reconfiguration structs. `struct l2cap_chan` is the per-channel state holder with addresses, PSM/CID, MTUs, mode, security, configuration state, ERTM/streaming sequence state, credits, timers, queues, operation callbacks, and locking. `struct l2cap_conn` represents an L2CAP link over an HCI connection with feature masks, fixed channels, info state, TX identifier allocation, pending RX work, SMP channel, channel list, users, lock, and refcount. `struct l2cap_ops` lets socket or protocol users customize receive, teardown, close, state changes, allocation, filtering, suspend/resume, and deferred setup behavior.

## Control Flow

L2CAP sockets or users create channels, add PSM/SCID bindings, connect over HCI links, negotiate configuration, send and receive segmented data, and close channels. Timers drive connection, disconnection, retransmission, monitor, ack, info, and encryption waits. ERTM state uses sequence numbers, SREJ/retrans lists, tx/rx state enums, and local/remote busy handling. LE credit-based and enhanced credit modes use credits, MTU/MPS values, and multi-CID connection request/response formats. Connection users can register probe/remove callbacks against an L2CAP connection.

## Dependencies

The header depends on Bluetooth common types and logging, HCI connection/channel types, skbuff queues, delayed work, IDA, kref, mutexes, atomics, unaligned access, sockets, and optional module parameters `disable_ertm` and `enable_ecred`.

## Integration Points

HCI core calls L2CAP connect/disconnect indications and ACL data receive functions declared in `hci_core.h`. Socket code uses `l2cap_pinfo`, socket address/options, and channel operations. SMP, ATT, RFCOMM, and other protocols rely on fixed or dynamic L2CAP channels. Management and security paths interact through `l2cap_chan_check_security` and deferred response helpers.

## Risks

The channel state machine is highly concurrent: timers hold channel references, locks use explicit nesting levels, and delayed work cancellation must balance `l2cap_chan_hold`/`put`. Wire option parsing and flexible-array ECRED structures require strict length checks. ERTM sequence arithmetic depends on `tx_win_max`. Credit accounting, busy signaling, and security-pending flags can cause stalls if transitions are missed.

## Test/Build Signals

Build signals include L2CAP socket builds, LE disabled/enabled configurations, and ERTM/ECRED options. Runtime signals include BR/EDR and LE connection setup, configuration negotiation, fixed channels, LE credit and ECRED flows, retransmission/monitor timeout behavior, busy handling, segmentation/reassembly, channel close/disconnect, and HCI ACL data delivery.
