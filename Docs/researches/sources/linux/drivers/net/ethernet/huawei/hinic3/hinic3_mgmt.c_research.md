# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_mgmt.c

## Purpose
Handles PF-to-management asynchronous and response messages delivered through AEQs, including segment reassembly, synchronous response completion, unsupported-command ACK generation, and management workqueue lifecycle.

## Important APIs/Data Structures
Exports `hinic3_pf_to_mgmt_init()`, `hinic3_pf_to_mgmt_free()`, `hinic3_flush_mgmt_workq()`, and `hinic3_mgmt_msg_aeqe_handler()`. Uses `struct hinic3_msg_pf_to_mgmt`, `struct hinic3_recv_msg`, and `struct mgmt_msg_handle_work` from `hinic3_mgmt.h`. Constants define max PF buffer size, segment length, async flag, and bogus sequence ID.

## Control Flow
Initialization allocates PF management state, a single-thread workqueue, receive buffers, response buffers, and ACK buffer. AEQ handler first routes mailbox-source messages to `hinic3_mbox_func_aeqe_handler()`. Other messages are reassembled segment-by-segment with sequence and size validation. Complete responses wake synchronous waiters if message IDs match; complete management-to-PF sends are queued to work that currently sends an unsupported status ACK when needed.

## Dependencies
Depends on AEQ delivery, mailbox header macros, mailbox response sending, HWIF PF/VF checks, Linux completions/workqueues/spinlocks, and management status constants.

## Integration Points
`hinic3_hwdev.c` initializes this only for PFs and registers `HINIC3_MSG_FROM_FW` AEQ handling. Lower-layer remove flushes this workqueue before detaching auxiliary devices. `hinic3_set_api_stop()` completes pending waits on chip disappearance.

## Risks
This implementation does not dispatch meaningful async management commands yet; it replies unsupported to acknowledged sends. Segment validation resets sequence state on error but drops the malformed message. Response completion depends on `sync_msg_id`/`event_flag`, so mismatches are logged and ignored.

## Test/Build Signals
PF probe should allocate this channel. Tests should inject segmented responses, async messages, unsupported ACK paths, and teardown while management work is queued.
