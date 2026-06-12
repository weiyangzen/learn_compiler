# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_mbox.c

## Purpose
Implements the mailbox transport between functions and management firmware/PF. It handles segmented inline messages, DMA-backed messages, write-back status polling, response matching, receive reassembly, and mailbox channel allocation.

## Important APIs/Data Structures
Exports `hinic3_init_mbox()`, `hinic3_free_mbox()`, `hinic3_mbox_func_aeqe_handler()`, `hinic3_send_mbox_to_mgmt()`, `hinic3_send_mbox_to_mgmt_no_ack()`, and `hinic3_response_mbox_to_mgmt()`. Core structures are `struct hinic3_mbox`, `struct hinic3_msg_channel`, `struct hinic3_msg_desc`, `struct hinic3_send_mbox`, and DMA queue structs. Header bitfields encode source, status, AEQ ID, message ID, command, length, module, segment length, ack mode, data type, sequence, last, and direction.

## Control Flow
Initialization allocates the mailbox object, workqueue, management message buffers, DMA queues, optional VF-to-PF channel, write-back status DMA buffer, and sets the MMIO data pointer. Send operations serialize with `mbox_send_lock`, assign message IDs for acknowledged sends, optionally prepare a DMA descriptor, segment payloads into 48-byte chunks, write header/data to mailbox MMIO with dword byte swapping, trigger hardware, poll write-back status for each segment, then wait for an AEQ-delivered response. Receive handler validates source/direction, checks segment order, reassembles payload, and marks acknowledged responses complete.

## Dependencies
Depends on DMA coherent allocation, CSR mailbox offsets, HWIF MMIO, AEQ delivery, common wait helper, management ABI fields from `hinic3_mbox.h`, and chip-present state from `hinic3_hwdev`.

## Integration Points
`hinic3_hwdev.c` initializes mailbox after AEQs and registers AEQ callbacks. Nearly all firmware command wrappers in `hinic3_hw_comm.c`, `hinic3_hw_cfg.c`, and `hinic3_nic_cfg.c` send through this layer. `hinic3_mgmt.c` forwards MBOX-sourced AEQs here.

## Risks
The transport is highly stateful: sequence validation, message ID wrap, event flags, write-back DMA, and locks must align. Timeout paths dump AEQ state and mark events, but stale responses could arrive later. DMA queue full handling returns busy; management command wrappers generally surface it as generic failures.

## Test/Build Signals
Probe firmware commands validate synchronous mailbox flow. Stress tests should issue concurrent commands, no-ack commands, large DMA-backed commands, and timeout/removal while waiting. Build checks validate bitfield and endian helper availability.
