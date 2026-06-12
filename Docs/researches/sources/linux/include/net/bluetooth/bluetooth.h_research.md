# Research: sources/linux/include/net/bluetooth/bluetooth.h

## Purpose

This header is the common in-kernel Bluetooth socket and utility contract. It defines protocol numbers, socket options, security and PHY constants, ISO QoS structures, codec descriptions, shared Bluetooth logging helpers, common socket state, Bluetooth address helpers, shared skb control metadata, and subsystem init/exit hooks.

## Important APIs/Data Structures

Key data structures include `bdaddr_t`, `struct bt_sock`, `struct bt_sock_list`, `struct bt_skb_cb`, `struct l2cap_ctrl`, `struct hci_ctrl`, `struct mgmt_ctrl`, ISO QoS structs, and codec capability structs. APIs include `bt_sock_register`, `bt_sock_alloc`, common recv/poll/ioctl/wait helpers, accept queue helpers, skb allocation/send helpers, error/status conversion, HCI socket flag helpers, procfs/sysfs init, L2CAP/SCO/ISO/mgmt init and cleanup, and socket reclassification.

## Control Flow

Protocol modules register socket families through `bt_sock_register`. Socket implementations embed `struct bt_sock`, use common accept queue helpers for listening sockets, and rely on shared recv/poll/ioctl behavior. Outbound messages allocate skbs through `bt_skb_send_alloc`, `bt_skb_sendmsg`, or `bt_skb_sendmmsg`, which reserve Bluetooth headroom, copy user data, set priority, and optionally chain fragments. The shared `bt_skb_cb` union carries per-packet control state for L2CAP, HCI, management, credentials, packet status, and sequence numbers.

## Dependencies

It depends on kernel sockets, poll, seq_file, ethtool timestamp info, skbuff helpers, optional debug configuration, and configuration gates for BR/EDR and LE protocol modules.

## Integration Points

HCI, L2CAP, SCO, ISO, management, procfs, sysfs, and ethtool timestamp paths use this header. It also defines user-facing socket option numbers and address/security constants shared with protocol implementations.

## Risks

The skb control block is shared storage; users must not overwrite fields needed by another layer. `bt_skb_sendmsg()` must not be called with `lock_sock` held, and its fragment chaining in `bt_skb_sendmmsg()` returns the already-built skb if a later fragment allocation fails. Address type helpers must stay aligned with BR/EDR and LE semantics. Configuration guards must provide consistent stubs when protocols are disabled.

## Test/Build Signals

Build signals include Bluetooth core builds with debug, BR/EDR disabled, and LE disabled configurations. Runtime signals include protocol socket registration, accept queue behavior, recv/poll/ioctl paths, skb allocation and fragmentation, HCI socket metadata, and init/exit of L2CAP, SCO, ISO, and management modules.
