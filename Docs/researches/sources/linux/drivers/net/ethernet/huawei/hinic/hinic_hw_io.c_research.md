# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_io.c

## Purpose

This file initializes, creates, and tears down HiNIC IO resources: completion event queues, work queues, doorbell pages, command queues, send/receive queue pairs, consumer-index DMA memory, hardware queue contexts, and work-queue page-size configuration.

## Important APIs/Data Structures

- Public APIs are `hinic_io_init`, `hinic_io_free`, `hinic_io_create_qps`, `hinic_io_destroy_qps`, and `hinic_set_wq_page_size`.
- `struct hinic_func_to_io` owns CEQs, WQ allocator state, SQ/RQ WQ arrays, QPs, doorbell mappings, CMDQs, CI DMA area, and NIC config state.
- `struct hinic_free_db_area` tracks free 4 KB doorbell pages with a semaphore-protected ring.
- QP context writing uses `struct hinic_sq_ctxt_block`, `struct hinic_rq_ctxt_block`, and `struct hinic_cmdq_buf`.

## Control Flow

- `hinic_io_init` initializes CEQs, allocates WQ infrastructure, maps the doorbell BAR, initializes doorbell free-list state, reserves doorbell areas for CMDQs, sets WQ page size, and initializes CMDQs.
- `hinic_io_create_qps` allocates QP/SQ/RQ/sq_db arrays, allocates coherent CI memory, initializes each QP, writes SQ/RQ contexts to hardware via CMDQ, and cleans offload contexts.
- `init_qp` allocates SQ/RQ WQs, reserves a SQ doorbell page, initializes SQ and RQ software structures, and unwinds in reverse on failure.
- `write_sq_ctxts` and `write_rq_ctxts` prepare context blocks for all QPs and send `IO_CMD_MODIFY_QUEUE_CTXT` through CMDQ.
- Teardown destroys QPs, releases CI memory, frees arrays, frees CMDQs, returns doorbell areas, unmaps doorbells, frees WQs, and frees CEQs.

## Dependencies

- Uses CEQ lifecycle from `hinic_hw_eqs.c`.
- Uses WQ allocation/free APIs and QP context preparation from QP/WQ headers.
- Uses CMDQ buffer allocation and direct-response command submission.
- Uses management messaging to set WQ page size and indirectly through CMDQ context programming.
- Uses PCI BAR mapping and coherent DMA.

## Integration Points

- `hinic_hw_dev.c` calls `hinic_io_init` during `ifup` before creating QPs and calls `hinic_io_free` during `ifdown`.
- `hinic_hw_cmdq.c` is initialized here and later used by this same file to program SQ/RQ contexts.
- SQ/RQ resources initialized here are returned to upper layers through `hinic_hwdev_get_sq` and `hinic_hwdev_get_rq`.
- Doorbell areas are shared between CMDQs and SQs through the local free-list allocator.

## Risks

- Doorbell allocation uses a fixed-size ring and semaphore; leaks or double returns corrupt future queue doorbells.
- `write_qp_ctxts` returns a boolean-style OR of two command results, which collapses exact error codes.
- WQ page-size changes are firmware-visible and must be restored for non-VF teardown paths.
- QP creation partially initializes many arrays; error labels must destroy only successfully initialized QPs.
- CI DMA size depends on `num_qps`; destroy must use the same count used at creation.

## Test/Build Signals

- Build signal: this file must resolve CEQ, WQ, CMDQ, QP, and management structures across the listed headers.
- Initialization signal: `hinic_io_init` should produce usable CEQs, mapped doorbells, WQ allocator state, and initialized CMDQs.
- Runtime signal: QP context writes return zero command transport status and zero direct response.
- Teardown signal: `hinic_io_destroy_qps` and `hinic_io_free` should release all explicit DMA, BAR, doorbell, WQ, and CEQ resources.
