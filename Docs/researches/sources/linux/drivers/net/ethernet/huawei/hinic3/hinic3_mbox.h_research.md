# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_mbox.h

## Purpose
Declares mailbox header encoding, message direction/ack/data enums, channel state structures, and public mailbox APIs.

## Important APIs/Data Structures
`MBOX_MSG_HEADER_*` masks and `MBOX_MSG_HEADER_SET/GET` define the 64-bit mailbox header ABI. Enums describe send/response direction, ack/no-ack, inline/DMA data, source, and AEQ routing. `struct hinic3_msg_desc` tracks reassembled message buffers and IDs. `struct hinic3_msg_channel` holds receive and response descriptors. `struct hinic3_send_mbox` owns MMIO data pointer and write-back DMA status. `struct mbox_dma_queue` manages DMA payload slots. `struct hinic3_mbox` aggregates locks, queues, channels, workqueue, message ID, and event flag.

## Control Flow
Callers initialize mailbox once, then send synchronous or no-ack messages to management, respond to management, or feed AEQ-delivered segments into the receive handler.

## Dependencies
Depends on Linux bitfield and mutex headers, forward declarations for `hinic3_hwdev` and `mgmt_msg_params`, and management module/command users.

## Integration Points
Included by management, hardware common, hardware config, NIC config, and hardware device setup. AEQ callbacks use `hinic3_mbox_func_aeqe_handler()` for mailbox-originated events.

## Risks
The 64-bit header layout is firmware ABI. Misinterpreting `SOURCE`, `DIRECTION`, `NO_ACK`, or `DATA_TYPE` changes routing/completion behavior. Locks have documented hierarchy `mbox_send_lock -> mbox_seg_send_lock`; violations can deadlock.

## Test/Build Signals
Compile-time checks cover header macros and structure visibility. Runtime signals are successful management commands, response matching, and VF-to-PF channel allocation on VF devices.
