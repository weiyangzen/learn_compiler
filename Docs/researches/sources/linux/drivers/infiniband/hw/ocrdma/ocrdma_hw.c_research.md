# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_hw.c

## Purpose
`ocrdma_hw.c` is the OCRDMA hardware-control implementation. It owns firmware mailbox command submission, event/completion queue setup, interrupt dispatch, device capability discovery, address-handle table setup, PD preallocation, CQ/QP/SRQ/MR mailbox operations, link/PHY/controller queries, DCBX service-level discovery, and hardware cleanup. In the driver stack, this file is the bridge between RDMA core/verbs objects and the Emulex/BE RoCE firmware command interface described by `ocrdma_sli.h`.

## Important APIs and Data Structures
- Public entry points include `ocrdma_init_hw()`, `ocrdma_cleanup_hw()`, `ocrdma_mbx_create_cq()`, `ocrdma_mbx_create_qp()`, `ocrdma_mbx_modify_qp()`, `ocrdma_mbx_destroy_qp()`, `ocrdma_mbx_create_srq()`, `ocrdma_reg_mr()`, `ocrdma_mbx_rdma_stats()`, `ocrdma_alloc_av()`, `ocrdma_free_av()`, `ocrdma_qp_state_change()`, `ocrdma_flush_qp()`, `ocrdma_ring_cq_db()`, `ocrdma_get_irq()`, and `ocrdma_init_service_level()`.
- Queue state is represented through `struct ocrdma_queue_info`, `struct ocrdma_eq`, `dev->mq.cq`, and `dev->mq.sq`. The mailbox queue uses `dev->mqe_ctx` for tag tracking, wait queue completion, serialization, and firmware timeout state.
- Firmware commands and responses are populated through SLI structures such as `struct ocrdma_mqe`, `struct ocrdma_mbx_hdr`, `struct ocrdma_create_cq`, `struct ocrdma_create_qp_req`, `struct ocrdma_modify_qp`, `struct ocrdma_reg_nsmr`, `struct ocrdma_rdma_stats_req`, and many related response structures.
- Resource state is cached in `struct ocrdma_dev`: `dev->attr`, `dev->phy`, `dev->eq_tbl`, `dev->cq_tbl`, `dev->qp_tbl`, `dev->av_tbl`, `dev->pd_mgr`, `dev->stats_mem`, `dev->pfc_state`, and `dev->sl`.

## Control Flow
- Initialization begins in `ocrdma_init_hw()`: create EQs, create the mailbox CQ/MQ pair, query firmware configuration, query device capabilities, query firmware version, create the AH table, query PHY information, and query controller attributes. Each failure path rolls back the resources already created.
- Mailbox commands are serialized by `ocrdma_mbx_cmd()`. It locks `dev->mqe_ctx.lock`, posts an MQE with a tag, rings the mailbox doorbell, waits up to 30 seconds for `ocrdma_process_mcqe()` to mark completion, copies the response back, and maps CQE or mailbox status bits to Linux errno values.
- Non-embedded mailbox commands use DMA payload memory and `ocrdma_nonemb_mbx_cmd()`, which relies on `ocrdma_mbx_cmd()` for CQE handling and then checks the payload response status.
- Interrupt processing starts in `ocrdma_irq_handler()`. The handler drains valid EQEs within a budget, rings the EQ doorbell for consumed entries, dispatches CQ IDs to `ocrdma_cq_handler()`, and rearms the EQ. The mailbox CQ path handles async CQEs and command completions; normal CQs invoke RDMA completion handlers and possible buddy-CQ callbacks for flushed QPs.
- QP creation builds SQ, optional RQ or SRQ linkage, optional IRD queue, access flags, CQ IDs, DPP settings, and ORD/IRD limits before issuing `OCRDMA_CMD_CREATE_QP`. Modify QP encodes IB attributes into firmware QP parameters, including GRH, VLAN, MAC, path MTU, PSNs, retry timers, atomic limits, and state.
- Cleanup in `ocrdma_cleanup_hw()` releases the PD pool, deletes the AH table, destroys the mailbox path, and destroys EQs.

## Dependencies
- Local headers: `ocrdma.h`, `ocrdma_hw.h`, `ocrdma_verbs.h`, and `ocrdma_ah.h`.
- SLI command layouts and bit masks from `ocrdma_sli.h` through `ocrdma_hw.h`.
- Kernel facilities: DMA coherent allocation, PCI device state, IRQ registration, wait queues, mutexes, spinlocks, delayed work, list traversal, endian helpers, and MMIO doorbell writes.
- RDMA core APIs: IB QP/CQ/SRQ/MR state, AH attributes, GID helpers, event dispatch, and completion callbacks.
- BE RoCE lower layer: `be_roce_mcc_cmd()` for common-management commands and NIC-provided doorbell/MSI-X information in `dev->nic_info`.

## Integration Points
- Called by `ocrdma_main.c` during device add/remove through `ocrdma_init_hw()` and `ocrdma_cleanup_hw()`.
- Called by verbs code through prototypes in `ocrdma_hw.h` for PD, CQ, QP, SRQ, memory key, memory registration, address-vector, and QP flush/state operations.
- Called by `ocrdma_stats.c` via `ocrdma_mbx_rdma_stats()` to refresh or reset firmware RDMA counters.
- Dispatches RDMA core events for async CQ/QP/SRQ/device errors and link changes. Link events route back to `ocrdma_update_link_state()` from `ocrdma_main.c`.
- Uses `ocrdma_resolve_dmac()` and AH/GID helpers when programming address vectors for QP modification.

## Risks
- Mailbox timeout sets `dev->mqe_ctx.fw_error_state`, after which future mailbox commands are blocked; callers must tolerate broad hardware failure.
- Several invalid states call `BUG()`, including unexpected queue type, invalid CQ index, invalid EQ table lookup, and null QP in async QP-category error handling. Bad firmware IDs or table corruption can become fatal.
- Resource rollback is complex. QP/SRQ/CQ creation allocates DMA memory before mailbox commands; failure labels must stay aligned with what has actually been allocated.
- `ocrdma_alloc_stats_resources()` is used later by `ocrdma_mbx_rdma_stats()`; stats memory must exist before debugfs/PMA reads call into hardware stats.
- Endianness handling is explicit and conditional. Any new command structure must be converted consistently on big-endian systems.
- Interrupt moderation work reschedules itself every second; removal must cancel it before hardware teardown, as `ocrdma_main.c` does.

## Test and Build Signals
- Compile-time signals include complete struct/macro agreement with `ocrdma_sli.h`, valid prototypes in `ocrdma_hw.h`, and no missing RDMA core helper declarations.
- Runtime bring-up should show successful `ocrdma_init_hw()` sequencing, IRQ registration, firmware config/dev/fw version queries, AH table creation, PHY/controller attribute query, and a final driver-loaded log from `ocrdma_main.c`.
- Failure testing should exercise rollback paths for EQ, MQ, firmware query, AH table, PHY, and controller query failures.
- Functional signals include CQ interrupts invoking completion handlers, mailbox commands completing without 30-second timeout, QP state transitions generating expected flush-list behavior, RDMA stats mailbox refresh succeeding, and link events dispatching port active/error events.
