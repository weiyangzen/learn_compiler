# Research: sources/linux/drivers/accel/amdxdna/amdxdna_mailbox.c

## Purpose
- Implements the low-level ring-buffer mailbox transport used by AMD XDNA firmware channels, including message ID tracking, TX-space management, IRQ-driven RX processing, and channel lifecycle.

## Important APIs/Data Structures
- Public APIs: `xdnam_mailbox_create()`, `xdna_mailbox_alloc_channel()`, `xdna_mailbox_start_channel()`, `xdna_mailbox_send_msg()`, `xdna_mailbox_stop_channel()`, `xdna_mailbox_free_channel()`.
- Main state: `struct mailbox`, `struct mailbox_channel`, `struct xdna_msg_header`, and internal `struct mailbox_msg`.
- Key helpers: `mailbox_send_msg()`, `mailbox_get_msg()`, `mailbox_get_resp()`, `mailbox_acquire_msgid()`, `mailbox_release_msgid()`, `mailbox_rx_worker()`.

## Control Flow
- A channel is allocated with its own single-thread workqueue, then `xdna_mailbox_start_channel()` copies firmware-provided ring-buffer register metadata, snapshots head or tail pointers, initializes the xarray, and requests the IRQ.
- `xdna_mailbox_send_msg()` validates alignment and state, allocates a tracked message object, assigns a message ID with the high-bit magic tag, writes the packet into the X2I ring with tombstone wrap handling, and leaves the callback pending in the xarray.
- IRQs only queue `rx_work`; the worker clears the interrupt register, repeatedly parses I2X messages, resolves tracked response IDs, invokes callbacks, updates the head pointer, and marks the channel bad on protocol violations.
- Stop disables the IRQ, drains work, completes any remaining pending messages with `data == NULL`, and destroys the xarray state.

## Dependencies
- Depends on the mailbox resource descriptions from `amdxdna_mailbox.h` and tracepoints from `trace/events/amdxdna.h`.
- Called from `aie2_pci.c` after firmware publishes mailbox register offsets in SRAM.

## Integration Points
- This is the transport layer under all AIE2 firmware command messaging.
- The helper layer in `amdxdna_mailbox_helper.c` builds synchronous request or response waits on top of the callback mechanism implemented here.

## Risks
- Ring-buffer wrap handling relies on the firmware honoring the tombstone convention and pointer semantics exactly.
- Any bad-state transition disables further IRQ handling, so one malformed response can effectively kill firmware communication for the session.

## Test/Build Signals
- Build signals: successful linkage against IRQ, xarray, and tracepoint infrastructure.
- Runtime signals: stable request or response completion callbacks, monotonically advancing ring pointers, and no transitions into `bad_state` during normal firmware traffic.
