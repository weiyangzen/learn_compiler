# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma.h

## Purpose
This is the central internal header for the VMware PVRDMA driver. It defines driver object wrappers, device state, register helpers, conversion helpers between IB and PVRDMA enums, and prototypes shared across the implementation files.

## Important APIs/Data Structures
Major structs include `pvrdma_dev`, `pvrdma_qp`, `pvrdma_cq`, `pvrdma_srq`, `pvrdma_pd`, `pvrdma_ucontext`, `pvrdma_user_mr`, `pvrdma_page_dir`, and UAR/id-table structs. Inline `to_v*()` helpers convert RDMA core objects to driver wrappers. Register helpers read/write BAR-mapped device registers and UAR doorbells. Conversion helpers map MTU, port state, QP state, opcodes, WC statuses, network types, and access/send flags.

## Control Flow
The header does not execute flow itself, but it establishes the shared lifecycle: PCI probe creates `pvrdma_dev`, verbs create object wrappers, command helpers talk to the device through shared slots, and doorbells notify CQs/QPs through the driver UAR.

## Dependencies
It includes Linux PCI, interrupt, synchronization, workqueue, RDMA core, RDMA iterator, user ABI, `pvrdma_ring.h`, `pvrdma_dev_api.h`, and `pvrdma_verbs.h`.

## Integration Points
Every PVRDMA source file includes this header. It is the bridge between kernel RDMA core callbacks, the device ABI, page-directory management, command posting, and object tables used by interrupt handlers.

## Risks
Many enum conversions are simple casts and rely on ABI value alignment between IB core and PVRDMA definitions. Object tables are indexed by handles modulo capability limits, so handle/table consistency is critical.

## Test/Build Signals
Compile-time signals include successful inclusion across all PVRDMA files and `BUILD_BUG_ON()` checks in implementation. Runtime signals include correct device registration, object create/destroy, and completion/event dispatch using these shared structs.
