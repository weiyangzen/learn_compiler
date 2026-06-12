# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/mbox.c

## Purpose
This file implements the RVU mailbox transport helpers used by AF, PF, and VF drivers. It sets up shared mailbox regions, allocates messages, resets headers, sends doorbell/interrupt notifications, waits for responses, validates response streams, and maps mailbox IDs to names for tracing/debugging.

## Important APIs and Data Structures
- `otx2_mbox_init()` initializes a contiguous mailbox region for multiple peers.
- `otx2_mbox_regions_init()` initializes mailboxes from per-peer region addresses and an enabled-PF bitmap.
- `cn20k_mbox_setup()` selects CN20K-specific TX/RX windows and trigger registers; `otx2_mbox_setup()` selects CN20K or legacy setup.
- `otx2_mbox_reset()` and `__otx2_mbox_reset()` clear per-device TX/RX headers and size counters.
- `otx2_mbox_destroy()` releases the per-device metadata array and clears base pointers.
- `otx2_mbox_alloc_msg_rsp()` reserves aligned request/response space and initializes `struct mbox_msghdr`.
- `otx2_mbox_msg_send()` and `otx2_mbox_msg_send_up()` send down/up messages through `otx2_mbox_msg_send_data()`.
- `otx2_mbox_wait_for_rsp()`, `otx2_mbox_busy_poll_for_rsp()`, `otx2_mbox_wait_for_zero()`, `otx2_mbox_get_rsp()`, `otx2_mbox_check_rsp_msgs()`, `otx2_reply_invalid_msg()`, `otx2_mbox_nonempty()`, and `otx2_mbox_id2name()` are response, status, and utility APIs.

## Control Flow
Setup first assigns TX/RX offsets and sizes by mailbox direction, then chooses a trigger register and device-id shift. CN20K setup uses the CN20K register definitions from `cn20k/reg.h`, while older devices use `rvu_reg.h` constants. Initialization allocates `mbox->dev`, computes each device's mailbox base, initializes each lock, and resets headers.

Message allocation locks the per-device mailbox, aligns request and response sizes to 16 bytes, checks TX/RX region capacity, increments the pending message count, zeros the request area, initializes version and next-message offset, clears the enclosing header, and unlocks.

Sending optionally copies from a bounce buffer into hardware mailbox memory, locks the per-device state, writes the TX header only if the peer has not already signaled one, resets local counters for the next batch, issues a write memory barrier, clears peer RX `num_msgs`, traces the first message, unlocks, reads the trigger register, ORs the message-direction bit, and writes it back to raise notification.

Response waiting loops until `num_msgs == msgs_acked`, either sleeping up to `MBOX_RSP_TIMEOUT` or busy-polling for roughly one second. Response retrieval and validation walk request and response message chains in parallel and require matching IDs and zero response return codes.

## Dependencies
The file depends on Linux module, interrupt, PCI, spinlock, timing, memory-barrier, MMIO, tracing, and allocation APIs. It includes `rvu_reg.h`, `cn20k/reg.h`, `cn20k/api.h`, `mbox.h`, `rvu_trace.h`, and `rvu.h`. Device detection relies on `is_cn20k(pdev)`.

## Integration Points
All mailbox users allocate request structs through these helpers, send the mailbox, wait for peer processing, and retrieve typed responses defined in `mbox.h`. AF/PF/VF interrupt handlers update `msgs_acked` elsewhere and use these counters to complete waits. Tracepoints observe send/wait/check paths, and invalid-message replies use the same allocation path as normal responses.

## Risks
- Correctness depends on shared-memory ordering: message contents must be visible before `num_msgs` and interrupt trigger writes.
- Capacity checks are per aggregate TX/RX window; callers must request accurate response sizes or later response validation may fail.
- `otx2_mbox_msg_send_data()` only initializes the TX header if `tx_hdr->sig` is zero; stale peer state can affect batching behavior.
- Bounce-buffer handling assumes `mdev->mbase` and `mdev->hwbase` regions have matching mailbox layouts.
- Wait loops rely on external interrupt/handler code updating `msgs_acked`; missing acknowledgements surface as `-EIO`.

## Test/Build Signals
Build signals include successful export of mailbox symbols and macro expansion of all message ID tables. Runtime signals include AF/PF/VF ready exchange, multi-message batches, timeout behavior on missing responses, invalid-message replies, CN20K and non-CN20K trigger operation, and successful response ID/return-code validation.
