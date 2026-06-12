# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_mgmt.h

## Purpose
Declares PF-to-management message state and lifecycle APIs for firmware messages delivered through AEQs.

## Important APIs/Data Structures
`struct hinic3_recv_msg` stores a receive buffer, message/sequence IDs, length, async flag, module, command, and completion. `enum comm_pf_to_mgmt_event_state` tracks synchronous send state. `struct hinic3_msg_pf_to_mgmt` owns workqueue, ACK buffer, receive/response accumulators, async/sync IDs, callback data slots, lock, and event flag. `struct mgmt_msg_handle_work` packages a completed received message for workqueue processing.

## Control Flow
PF setup calls `hinic3_pf_to_mgmt_init()`, AEQ callbacks call `hinic3_mgmt_msg_aeqe_handler()`, remove paths call `hinic3_flush_mgmt_workq()` and `hinic3_pf_to_mgmt_free()`.

## Dependencies
Includes mailbox and hardware-interface management definitions. Depends on Linux completions/work structs through included headers used by implementation context.

## Integration Points
`hinic3_hwdev.c` stores `struct hinic3_msg_pf_to_mgmt *` in `hwdev`; `hinic3_mgmt.c` implements the API; `hinic3_mbox.c` handles mailbox-source messages routed from this layer.

## Risks
Receive buffers are fixed-size management ABI buffers; segment validation must prevent overflow. Callback data array is sized by `MGMT_MOD_HW_MAX`, so module IDs must remain in range before callback use in future extensions.

## Test/Build Signals
Build validates structure and API visibility. Runtime validation needs PF firmware messages, response completion, and workqueue flush during remove.
