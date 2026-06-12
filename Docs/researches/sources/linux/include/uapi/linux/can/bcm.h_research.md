# Research: sources/linux/include/uapi/linux/can/bcm.h

## Purpose
This header defines the SocketCAN Broadcast Manager protocol ABI, used for cyclic CAN transmission tasks, receive subscriptions, timeouts, and change notifications.

## Important APIs/data structures
`struct bcm_timeval` provides seconds/useconds intervals. `struct bcm_msg_head` is the flexible message header containing opcode, flags, count, initial and recurring intervals, CAN ID, frame count, and appended `struct can_frame` entries. The opcode enum covers TX setup/delete/read/send/status/expired and RX setup/delete/read/status/timeout/changed. Flags include timer control, count events, announce behavior, CAN ID copy, RX filtering/checks, RTR handling, multi-index reset, and CAN FD frame mode.

## Control flow
User space writes a `bcm_msg_head` plus frames to a CAN BCM socket. The kernel creates, updates, or deletes transmission and receive jobs, then sends status, timeout, or changed messages back using the same header shape.

## Dependencies
It includes `linux/types.h` and `linux/can.h` for fixed-width types, `canid_t`, and frame definitions.

## Integration points
BCM sockets sit above PF_CAN and are used by applications needing periodic messages or content-change detection without implementing timers in user space. The optional CAN FD flag connects BCM behavior to FD frame layouts.

## Risks
The flexible frame array requires careful sizing, especially when `CAN_FD_FRAME` changes the expected frame interpretation. Timer units use `long`, so ABI details can vary across 32-bit and 64-bit user space. Incorrect flags can create persistent cyclic transmissions.

## Test/build signals
Runtime tests should configure cyclic TX, one-shot TX, RX changed subscriptions, and timeout notifications on a vcan interface. Build checks should cover 32-bit and 64-bit structure layout expectations.
