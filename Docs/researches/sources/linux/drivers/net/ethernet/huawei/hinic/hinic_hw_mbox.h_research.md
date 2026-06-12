# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_mbox.h

## Purpose

This header defines HiNIC mailbox constants, callback types, per-function mailbox state, send/receive records, work items, command-validation hooks, and exported function-to-function messaging APIs.

## Important APIs/Data Structures

- `struct hinic_recv_mbox` stores one assembled inbound or response mailbox message, completion, command/module, payload length, ACK type, message info, sequence id, and queued-message count.
- `struct hinic_send_mbox` stores the mailbox CSR data pointer plus DMA write-back status state.
- `struct hinic_mbox_func_to_func` owns global mailbox state, callback tables, semaphores, workqueue, per-function send/response slots, message id, event flag, lock, and VF random-id state.
- Callback types are `hinic_vf_mbox_cb` and `hinic_pf_mbox_cb`.
- Exported APIs cover callback registration, mailbox initialization/free, send to PF/VF/function, VF command validation, and VF random-id initialization.

## Control Flow

- Mailbox initialization allocates the state declared here and registers AEQ callbacks.
- Send APIs use `hinic_send_mbox` for hardware transfer and wait on `hinic_recv_mbox.recv_done` for responses.
- Receive AEQ handling fills `hinic_recv_mbox`, then queues `struct hinic_mbox_work` for callback dispatch.
- PF/VF callback registration toggles bits in `pf_mbox_cb_state` or `vf_mbox_cb_state`; unregister waits for running bits to clear.

## Dependencies

- Depends on `struct hinic_hwdev` and `enum hinic_mod_type` from the hardware device/interface headers.
- Uses mailbox CSR offsets in this header with HWIF register access from implementation code.
- Consumed by management and device initialization code for VF/PF message routing.

## Integration Points

- `hinic_hw_dev.h` embeds `struct hinic_mbox_func_to_func *` in `struct hinic_hwdev`.
- `hinic_hw_mgmt.c` uses `hinic_mbox_to_pf` when the current function is a VF.
- PF-side common command validation uses `struct vf_cmd_check_handle` arrays.
- Higher-level VF handling can call `hinic_mbox_to_vf` and register module callbacks.

## Risks

- `HINIC_MAX_FUNCTIONS` allocates large per-function arrays; allocation failure must unwind completely.
- Message length limits distinguish raw mailbox buffer size from maximum data size.
- Callback state bit numbering is shared between PF and VF callback tables; callers must use the matching register/unregister API.
- CSR offsets and segment constants are hardware ABI.

## Test/Build Signals

- Build signal: all mailbox users should compile against the exported send and callback prototypes.
- Runtime signal: per-function `mbox_resp` and `mbox_send` slots should receive completions and queued work without exceeding message count limits.
- Validation signal: command check handlers can reject malformed VF payloads before management forwarding.
