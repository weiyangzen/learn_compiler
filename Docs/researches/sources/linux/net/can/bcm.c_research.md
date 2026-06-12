# Research: sources/linux/net/can/bcm.c

## Purpose
`bcm.c` implements the PF_CAN Broadcast Manager protocol (`CAN_BCM`). It lets userspace create socket-managed CAN/CAN FD transmit jobs, receive filters, content-change notifications, timeout monitoring, RTR replies, and one-shot sends.

## Important APIs/data structures
- `struct bcm_sock` extends `struct sock` with bound interface state, TX/RX operation lists, notifier linkage, dropped-message accounting, and optional procfs entry.
- `struct bcm_op` models one BCM job: CAN id, flags, timers, frame arrays, last received frames, counters, socket owner, and registered receive device.
- `bcm_sendmsg()` decodes `struct bcm_msg_head` opcodes such as `TX_SETUP`, `RX_SETUP`, `TX_DELETE`, `RX_DELETE`, `TX_READ`, `RX_READ`, and `TX_SEND`.
- `bcm_rx_handler()` is the `can_rx_register()` callback for receive jobs.
- `bcm_can_tx()` and `bcm_tx_timeout_handler()` perform immediate and cyclic sends using `can_send()`.

## Control flow
Module init registers per-net proc support, a CAN netdevice notifier, and the `CAN_BCM` protocol. A socket `connect()` binds a default CAN interface or `any`; subsequent `sendmsg()` calls create or update jobs.

TX setup stores one or more CAN frames and optionally starts hrtimers; timer expiry sends frames cyclically and can emit `TX_EXPIRED`. RX setup stores filter/comparison frames, registers with PF_CAN, and arms timeout/throttle timers. On a matching CAN frame, `bcm_rx_handler()` validates frame type, updates counters, compares data or multiplexed entries, queues `RX_CHANGED` notifications, replies to RTR requests, and restarts receive timeouts.

## Dependencies
The file depends on PF_CAN core helpers `can_proto_register()`, `can_send()`, and `can_rx_register()`, CAN skb extensions, CAN BCM uapi structures, hrtimers, procfs, netdevice lookup, and socket queues.

## Integration points
It is exposed as a `SOCK_DGRAM` PF_CAN protocol with `bcm_ops`. It integrates with `/proc/net/can-bcm` when procfs is enabled, with netdevice notifications for unregister/down handling, and with PF_CAN receive filters for RX jobs.

## Risks
BCM jobs combine hrtimers, socket teardown, RCU freeing, and netdevice unregister, so cancellation and unregister order are high risk. Frame-array sizes depend on `CAN_FD_FRAME`, `nframes`, and user-provided message length. Receive throttling uses internal flags in `canfd_frame.flags`, which must be cleaned before delivery to userspace.

## Test/build signals
Build signals include `CAN_BCM` protocol registration and procfs conditional compilation. Runtime signals include successful `connect()`, `TX_SETUP` cyclic output, `RX_CHANGED` and `RX_TIMEOUT` user messages, correct unregister behavior on device removal, and `can_proto_register(&bcm_can_proto)` succeeding.
