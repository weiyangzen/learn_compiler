# Research: sources/linux/drivers/media/platform/amphion/vpu_mbox.c

## Purpose

This file implements mailbox-channel setup and send/receive helpers for Amphion VPU firmware communication. It requests named mailbox channels, routes inbound mailbox data to the VPU ISR path, frees channels during runtime suspend/remove, and sends command/data mailbox notifications to firmware.

## Important APIs/Data Structures

- `struct vpu_mbox` from `vpu.h` stores a channel name, mailbox client, mailbox channel pointer, and blocking-send flag.
- `vpu_mbox_rx_callback()` converts inbound mailbox messages into `vpu_isr(core, irq_code)` calls.
- `vpu_mbox_init()` initializes channel names: `tx0` for type, `tx1` for data, and `rx` for receive.
- `vpu_mbox_request()` requests all three channels for a core.
- `vpu_mbox_free()` releases all three channels and clears pointers.
- `vpu_mbox_send_type()` sends only a message type; `vpu_mbox_send_msg()` sends data on `tx1` followed by type on `tx0`.

## Control Flow

- Core probe calls `vpu_mbox_init()` to name channels, but channels are requested later when runtime PM resumes the core.
- Runtime resume calls `vpu_mbox_request()`, which requests `tx0`, `tx1`, and `rx`; failure unwinds by freeing any already requested channels.
- Firmware inbound interrupts arrive through `vpu_mbox_rx_callback()` and enter the generic `vpu_isr()` message path.
- Command submission writes RPC command data first and then calls `vpu_mbox_send_type(core, COMMAND)`.
- Boot synchronization sends data-bearing mailbox messages for RPC buffer offset, boot address, and init-done during the sync IRQ handling path.
- Runtime suspend/remove calls `vpu_mbox_free()`.

## Dependencies

- Uses Linux mailbox framework APIs: `mbox_request_channel_byname()`, `mbox_send_message()`, and `mbox_free_channel()`.
- Depends on `vpu_msgs.c` for `vpu_isr()`.
- Uses `vpu_core_type_desc()` through shared helpers/macros for debug messages.

## Integration Points

- `vpu_core.c` calls init/request/free from probe and runtime PM callbacks.
- `vpu_cmds.c` calls `vpu_mbox_send_type()` after placing a command in the RPC command ring.
- `vpu_msgs.c` calls `vpu_mbox_send_msg()` during `VPU_IRQ_CODE_SYNC` processing to provide firmware boot parameters.
- Device tree mailbox channel names must match `tx0`, `tx1`, and `rx`.

## Risks

- `vpu_mbox_send_type()` and `vpu_mbox_send_msg()` assume channels are valid; callers must ensure runtime PM has requested channels.
- Receive callback dereferences the message as `u32`; mailbox providers must deliver that format.
- If channel request partially fails, all channels are freed, so subsequent sends before another successful request would fail.
- The order in `vpu_mbox_send_msg()` matters: data is sent before type to match firmware expectations.

## Test/Build Signals

- Build signal: mailbox helper declarations resolve for core, command, and message code.
- Probe/runtime signal: runtime resume logs successful mailbox request and runtime suspend logs free.
- Firmware signal: boot sync progresses after `PRC_BUF_OFFSET`, `BOOT_ADDRESS`, and `INIT_DONE` mailbox messages.
- Error signal: missing device-tree mailbox names produce `Failed to request mbox chan` probe/runtime errors.
