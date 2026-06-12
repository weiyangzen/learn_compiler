# Research: sources/linux/drivers/media/platform/amphion/vpu_mbox.h

## Purpose

This header declares the mailbox helper API that connects Amphion VPU cores to the Linux mailbox framework and firmware interrupt/command notification paths.

## Important APIs/Data Structures

- `vpu_mbox_init()` initializes per-core mailbox descriptors and names.
- `vpu_mbox_request()` requests the configured mailbox channels from the device.
- `vpu_mbox_free()` releases requested channels.
- `vpu_mbox_send_msg()` sends a data word and then a type word.
- `vpu_mbox_send_type()` sends a type-only notification.

## Control Flow

- Core probe initializes mailbox metadata; runtime resume requests channels; runtime suspend frees them.
- Command submission calls `vpu_mbox_send_type()` after writing the RPC command ring.
- Boot-sync handling calls `vpu_mbox_send_msg()` for firmware parameters.
- Receive callbacks are implemented in `vpu_mbox.c` and forward messages to `vpu_isr()`.

## Dependencies

- Requires `struct vpu_core` from `vpu.h`.
- Implemented by `vpu_mbox.c`; consumed by `vpu_core.c`, `vpu_cmds.c`, and `vpu_msgs.c`.
- Depends at runtime on mailbox channels provided by platform firmware/device tree.

## Integration Points

- Runtime PM in `vpu_core.c` brackets mailbox availability.
- Firmware command path in `vpu_cmds.c` uses type notifications as command interrupts.
- Firmware boot/message path in `vpu_msgs.c` uses data+type notifications for boot handshaking.

## Risks

- The header does not expose validity checks, so callers must avoid sends while channels are unrequested.
- Type-only and data+type sends are different firmware protocols; using the wrong helper can break boot or command delivery.
- Channel lifecycle is tied to runtime PM, so suspend/resume bugs can surface as null mailbox channel use.

## Test/Build Signals

- Build signal: all mailbox users compile against these declarations.
- Runtime signal: mailbox request/free occurs with core runtime PM and command notifications produce firmware responses.
- Failure signal: timeout in command or boot paths can indicate mailbox send/receive failure.
