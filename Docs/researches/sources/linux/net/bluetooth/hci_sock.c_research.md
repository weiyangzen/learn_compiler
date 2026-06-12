# Research: sources/linux/net/bluetooth/hci_sock.c

## Purpose

`hci_sock.c` implements the PF_BLUETOOTH HCI raw socket family. It exposes raw, user, monitor, logging, and management/control HCI channels to user space, routes HCI frames and monitor events to bound sockets, validates send paths and ioctls, manages per-socket security filters and metadata, and registers the HCI socket protocol with the Bluetooth socket core.

## Important APIs and Data Structures

- Per-socket state is stored in `struct hci_pinfo`, accessed through `hci_pi(sk)`. It contains the base `struct bt_sock`, bound `struct hci_dev *hdev`, HCI packet filter, control-message mask, HCI channel, socket flags, monitor cookie, task command name, and MTU.
- Global registries include `hci_sk_list` for all HCI sockets, `mgmt_chan_list` protected by `mgmt_chan_list_lock`, `sock_cookie_ida` for monitor control cookies, and `monitor_promisc` for active monitor sockets.
- Exported helpers include `hci_sock_set_flag()`, `hci_sock_clear_flag()`, `hci_sock_test_flag()`, `hci_sock_get_channel()`, `hci_sock_get_cookie()`, `hci_send_to_sock()`, `hci_send_to_channel()`, `hci_send_to_monitor()`, `hci_send_monitor_ctrl_event()`, `hci_sock_dev_event()`, `hci_mgmt_chan_register()`, and `hci_mgmt_chan_unregister()`.
- Security/filter structures include `struct hci_sec_filter`, `hci_sec_filter`, `struct hci_filter`, and `is_filtered_packet()`.
- Socket operations are provided by `hci_sock_ops`: release, bind, getname, sendmsg, recvmsg, ioctl, compat_ioctl, poll, setsockopt, and getsockopt.
- Protocol registration uses `hci_sk_proto`, `hci_sock_family_ops`, `hci_sock_create()`, `hci_sock_init()`, and `hci_sock_cleanup()`.
- Monitor-frame constructors include `create_monitor_event()`, `create_monitor_ctrl_open()`, `create_monitor_ctrl_close()`, `create_monitor_ctrl_command()`, and `send_monitor_note()`.

## Control Flow

Socket creation requires `SOCK_RAW`, assigns `hci_sock_ops`, allocates a Bluetooth socket with `hci_sk_proto`, sets `hci_sock_destruct()`, and links the socket into `hci_sk_list`.

`hci_sock_bind()` selects behavior by `sockaddr_hci.hci_channel`. Raw sockets may bind to a device or `HCI_DEV_NONE`, increment device promiscuous count, generate monitor cookies, and become trusted when the caller has `CAP_NET_ADMIN`. User-channel sockets require `CAP_NET_ADMIN`, a concrete device, and exclusive `HCI_USER_CHANNEL` ownership; binding removes the controller from mgmt indexes, opens the device, and sends monitor open events. Monitor sockets require `CAP_NET_RAW`, receive subsystem notes plus replayed device/control state, and increment `monitor_promisc`. Logging sockets require `CAP_NET_ADMIN`. Management/control channels use `hci_mgmt_chan_find()`, trust privileged callers, and initialize default management event flags for `HCI_CHANNEL_CONTROL`.

Receive delivery is fan-out based. `hci_send_to_sock()` sends HCI frames to bound RAW and USER sockets for the same device, respecting the raw packet filter and suppressing the originating socket. `hci_send_to_channel()` sends a cloned skb to sockets on an exact channel that have a required flag, optionally skipping the sender. `hci_send_to_monitor()` wraps HCI traffic in `struct hci_mon_hdr`, chooses monitor opcodes by packet type and direction, copies peer credentials, and sends to trusted monitor sockets. `hci_send_monitor_ctrl_event()` builds monitor control events for control-channel sockets and relays them to monitors.

`hci_sock_sendmsg()` validates message flags and MTU, copies user data into an skb, and dispatches by channel. Management channels call `hci_mgmt_cmd()`, logging channels validate monitor-style user logging frames, monitor send is rejected, and raw/user channels require a live bound controller. User-channel sends accept command, ACL, SCO, ISO, and driver packet types and queue directly to `hdev->raw_q`. Raw command packets are checked against the security opcode filter unless the caller has `CAP_NET_RAW`; vendor commands go to `raw_q`, while normal commands are marked `HCI_REQ_START`, queued on `hdev->cmd_q`, and schedule `cmd_work`. Raw ACL/SCO/ISO data requires `CAP_NET_RAW` and queues to `raw_q`.

`hci_mgmt_cmd()` parses `struct mgmt_hdr`, validates payload length, mirrors control commands to monitor sockets, checks handler existence, trust flags, device index validity, setup/config/user-channel exclusion, unconfigured-device permissions, handler hdev requirements, fixed versus variable length, optional channel initialization, and then calls the selected management handler.

Release reverses bind state. It sends monitor close events for raw/user/control sockets, frees monitor cookies, unlinks the socket, closes user-channel devices through `hci_dev_do_close()`, clears `HCI_USER_CHANNEL`, re-adds mgmt indexes, decrements promiscuous counts, drops device references, orphans the socket, and releases the socket reference.

## Dependencies

The file depends on Linux socket, compat, task credential, IDA, unaligned access, timestamp, sk_buff, capability, and procfs support. Bluetooth dependencies include `bluetooth.h`, `hci_core.h`, `hci_mon.h`, `mgmt.h`, and `mgmt_util.h`.

It calls HCI core helpers for device lookup/reference management, open/close/reset, device and connection ioctls, inquiry, command queues, raw TX queues, device flags, reject lists, management index events, and HCI device list locking. It calls management helpers for command dispatch responses and version information, and uses Bluetooth socket helpers such as `bt_sock_alloc()`, `bt_sock_link()`, `bt_sock_unlink()`, `bt_sock_register()`, `bt_procfs_init()`, and credential passing.

## Integration Points

- HCI core TX/RX paths use `hci_send_to_sock()` and `hci_send_to_monitor()` to expose traffic to raw/user/monitor sockets.
- Device lifecycle code calls `hci_sock_dev_event()` so monitors see controller index transitions, raw sockets receive stack-internal device events, and sockets bound to unregistered devices wake with `EPIPE`.
- The management subsystem registers channels through `hci_mgmt_chan_register()` and receives user-space management commands through `hci_mgmt_cmd()`.
- User-channel sockets provide exclusive controller ownership for user-space HCI stacks by temporarily removing the controller from the mgmt index set.
- Monitor sockets consume replayed device index state, control socket open/close/command events, HCI traffic frames, system notes, and user logging frames.
- Legacy HCI ioctls on raw sockets bridge user-space tools to controller operations, connection information, inquiry, and reject-list updates.

## Risks

This file is a user-kernel boundary, so length, channel, capability, and state validation are critical. `sendmsg`, `setsockopt`, `getsockopt`, ioctls, management commands, and logging frames all parse user-controlled data.

Capability checks differ by channel and operation. Regressions can expose privileged HCI commands, raw data injection, monitor traffic, user-channel ownership, logging, or management operations to unprivileged callers. The raw command `hci_sec_filter` must remain aligned with safe opcode policy for non-`CAP_NET_RAW` users.

Lifetime and locking are sensitive. Socket state is protected with `lock_sock()`, global socket traversal with `hci_sk_list.lock`, management channel registration with `mgmt_chan_list_lock`, and device references with `hci_dev_get()`/`hci_dev_put()`. User-channel release must restore mgmt visibility and clear exclusive flags even when devices unregister.

Monitor events depend on stable cookie generation, credential copying, correct skb cloning/headroom, and accurate monitor length fields. Incorrect cloning or queueing can leak metadata, corrupt frames, or miss state transitions.

Raw and user send paths directly queue skbs to controller workqueues. Packet type validation, opcode storage, command/request flagging, and queue selection must remain consistent or commands can bypass sequencing, stall command flow, or reach drivers with malformed metadata.

## Test and Build Signals

Build signals include successful Bluetooth socket compilation with `CONFIG_COMPAT` both enabled and disabled, monitor support, management support, and procfs registration. Warnings around `sockaddr_hci` sizing, user-copy helpers, unaligned fields, and exported symbols are relevant.

Runtime signals include successful `hci_sock_init()` registration, `/proc` HCI socket visibility, raw socket bind/send/receive with filters, monitor socket replay and live traffic, user-channel exclusive bind/open/release behavior, logging frame validation, management command dispatch, and clean behavior when a bound controller unregisters.

Focused tests should cover unprivileged versus privileged raw commands, invalid packet types, truncated or oversized sendmsg payloads, malformed management headers, invalid management indexes, channel rebinds after unregister, monitor open/close cookie events, timestamp/control-message delivery on recvmsg, ioctl permission checks, MTU sockopts on management channels, and user-channel release restoring the controller to management.
