# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_eqs.h

## Purpose

This header defines HiNIC event queue register bitfields, event types, queue sizes, queue structures, callback structures, and lifecycle APIs for AEQs and CEQs.

## Important APIs/Data Structures

- Bitfield macros describe AEQ/CEQ control registers, EQ element descriptors, and consumer-index register fields.
- `enum hinic_eq_type` distinguishes AEQ from CEQ; `enum hinic_aeq_type` and `enum hinic_ceq_type` define dispatchable event ids.
- `struct hinic_aeq_elem` is the 64-byte AEQ element with data and descriptor.
- `struct hinic_eq` stores common per-queue state, DMA page arrays, MSI-X entry, IRQ name, AEQ work item, and CEQ tasklet.
- `struct hinic_aeqs` and `struct hinic_ceqs` aggregate queues and callback tables.

## Control Flow

- Device initialization creates AEQs with `hinic_aeqs_init`; IO initialization creates CEQs with `hinic_ceqs_init`.
- Subsystems register event handlers by event enum before expecting hardware events.
- Interrupt handlers in the C file read descriptor fields defined here to decide event type, payload size, wrap state, and CI update content.
- Teardown unregisters callbacks and frees queue groups through the declared free APIs.

## Dependencies

- Includes Linux workqueue, PCI, sizes, bitops, interrupt, and type headers.
- Depends on `hinic_hw_if.h` for HWIF access and function attributes.
- Referenced by device, management, mailbox, command queue, and IO layers.

## Integration Points

- `HINIC_MBX_FROM_FUNC`, `HINIC_MSG_FROM_MGMT_CPU`, and `HINIC_MBX_SEND_RSLT` connect AEQs to mailbox and management transports.
- `HINIC_CEQ_CMDQ` connects CEQs to command queue completions.
- Default lengths and `HINIC_EQ_PAGE_SIZE` are used by hardware-device and IO initialization.
- Dump helpers are invoked from command and management timeout paths.

## Risks

- Event enum values are hardware ABI; dispatch breaks if ids are changed.
- Queue size constants affect DMA allocation and register programming.
- Callback state bits must stay compatible with register/unregister logic in `hinic_hw_eqs.c`.
- `struct hinic_ceq_cb.ceqe_state` is declared as enum while manipulated as bit state; changes must preserve bitwise use.

## Test/Build Signals

- Build signal: all event consumers should compile against the callback prototypes declared here.
- Runtime signal: event ids should map to registered callbacks without "Unhandled AEQ/CEQ Event" logs.
- Teardown signal: unregister APIs wait for `HINIC_EQE_RUNNING` to clear before handler pointers are nulled.
