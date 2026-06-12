# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_ctrl_mbox.h

## Purpose

This header defines the raw BAR-memory control mailbox ABI shared between Octeon EP host driver code and firmware-facing mailbox implementation.

## Important APIs and Data Structures

- The large comment documents the BAR memory layout: info block, H2F queue info, F2H queue info, and two queue buffers.
- `OCTEP_CTRL_MBOX_MAGIC_NUMBER` validates mailbox ownership and layout.
- `OCTEP_CTRL_MBOX_MSG_HDR_FLAG_*` defines request, response, notification, and custom message flags.
- `enum octep_ctrl_mbox_status` defines invalid, init, ready, and uninit status values.
- `union octep_ctrl_mbox_msg_hdr` encodes VF metadata, payload size, flags, and message ID in two 64-bit words.
- `struct octep_ctrl_mbox_msg_buf` and `struct octep_ctrl_mbox_msg` define a small scatter-gather message interface.
- `struct octep_ctrl_mbox_q` and `struct octep_ctrl_mbox` store queue MMIO pointers, locks, BAR memory, host version, and firmware version bounds.
- Prototypes expose init, send, receive, and uninit.

## Control Flow

The header is declarative. It defines the layout consumed by `octep_ctrl_mbox.c`: initialize mailbox state from BAR memory, send messages through H2F queue, receive messages from F2H queue, and mark host uninitialized on teardown.

## Dependencies

The header assumes Linux integer types, `BIT()`, mutex, and `__iomem` annotations are available in including contexts. It is used by `octep_ctrl_mbox.c` and the typed control network layer.

## Integration Points

The typed network control protocol wraps its requests and responses in `struct octep_ctrl_mbox_msg`. PF/VF forwarding also relies on header fields such as `is_vf` and `vf_idx`.

## Risks

The ABI uses bitfields inside a union, so compiler layout expectations must remain compatible with the kernel/firmware contract. Payload size excludes the mailbox header and must match scatter-gather buffers supplied by callers. `OCTEP_CTRL_MBOX_MSG_DESC_MAX` limits messages to four buffers.

## Test and Build Signals

Build signals are type compatibility across the mailbox and control network sources. Runtime signals are firmware accepting host status/version, message IDs matching responses, VF notification routing working, and no queue overrun when payload sizes approach queue limits.
