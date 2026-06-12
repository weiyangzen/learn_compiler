# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.c

## Purpose

This file implements HiNIC function-to-function mailbox messaging, including PF-to-VF, VF-to-PF, callback registration, segmented mailbox send/receive, response waiting, VF command validation, VF random-id validation, AEQ integration, and mailbox resource lifecycle.

## Important APIs/Data Structures

- Public send APIs are `hinic_mbox_to_pf`, `hinic_mbox_to_vf`, and `hinic_mbox_to_func`.
- Callback APIs are `hinic_register_pf_mbox_cb`, `hinic_unregister_pf_mbox_cb`, `hinic_register_vf_mbox_cb`, and `hinic_unregister_vf_mbox_cb`.
- Lifecycle APIs are `hinic_func_to_func_init`, `hinic_func_to_func_free`, and `hinic_vf_mbox_random_id_init`.
- `struct hinic_mbox_func_to_func` owns send/receive mailboxes, workqueue, semaphores, callback tables, send message id, event state, random-id arrays, and HWIF/HWDEV pointers.
- Header bitfields encode message length, module, segment length, sequence id, direction, command, message id, status, and source function id.

## Control Flow

- Sending through `hinic_mbox_to_func` serializes senders, assigns a message id, sends one or more 48-byte segments through the mailbox CSR window, waits for a response completion, then copies response data/status.
- Segment sending writes the mailbox header and segment data into the mailbox area, programs mailbox interrupt/control CSRs, waits for write-back status or send-result AEQ completion, and validates success.
- Incoming mailbox AEQs enter `hinic_mbox_func_aeqe_handler`, validate source and optional VF random id, accumulate segments by source and direction, and either complete a response waiter or queue receive work.
- Receive work dispatches to VF callbacks when running as VF, or PF callbacks for VF-originated messages when running as PF/PPF, then sends an ACK response if requested.
- Initialization allocates per-function receive/response buffers for up to 512 functions, allocates write-back status DMA memory, registers AEQ handlers, and registers the common PF mailbox handler.

## Dependencies

- Uses HWIF register access for mailbox CSR window/control/result registers.
- Uses AEQ callback registration from `hinic_hw_eqs.c`.
- Uses management messaging to set VF random ids and to forward validated common VF commands.
- Uses command and IO context structures to validate VF-submitted COMM commands.
- Uses Linux completions, semaphores, spinlocks, workqueues, coherent DMA, and random-id generation.

## Integration Points

- `hinic_hw_mgmt.c` routes VF management messages through `hinic_mbox_to_pf`.
- `hinic_hw_dev.c` initializes mailbox state as part of PFHW setup and registers L2NIC mailbox callbacks for VFs.
- SR-IOV/port code can register module-specific PF/VF callbacks through the exported callback APIs.
- Common VF commands are validated locally and then forwarded to management firmware via `hinic_msg_to_mgmt`.

## Risks

- Segmented message assembly depends on sequence id and segment length validation; bad ordering resets sequence tracking.
- The synchronous response path relies on matching `send_msg_id` and event state under `mbox_lock`.
- Per-function queued work is capped by `HINIC_MAX_MSG_CNT_TO_PROCESS`; excess messages are dropped with a warning.
- VF random-id validation can reject messages and asynchronously refresh random ids, so compatibility depends on firmware support.
- Teardown destroys the workqueue before freeing mailbox resources to avoid use-after-free; reordering is dangerous.

## Test/Build Signals

- Build signal: mailbox code must compile with HWIF, management, command queue, IO, and device payload structures.
- Send signal: write-back status should become finished success for every mailbox segment.
- Response signal: `hinic_mbox_to_func` should receive a matching message id before timeout.
- Validation signal: invalid VF function ids, unsupported commands, bad queue contexts, and oversized payloads should be rejected before forwarding.
