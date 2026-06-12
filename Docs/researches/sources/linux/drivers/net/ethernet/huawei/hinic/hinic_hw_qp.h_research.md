# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.h

## Purpose

This header defines the HiNIC queue-pair software structures, queue sizes, RX buffer sizing, SQ doorbell bitfields, and exported SQ/RQ/QP helper APIs used by IO setup and packet datapaths.

## Important APIs/Data Structures

- `struct hinic_sq` stores HWIF, WQ, queue id, IRQ/MSI-X entry, HW CI address/DMA address, doorbell base, saved SKB array, and debug pointer.
- `struct hinic_rq` stores HWIF, WQ, queue id, affinity mask, IRQ/MSI-X entry, buffer size, saved SKB array, CQE arrays/DMA addresses, PI DMA memory, and debug pointer.
- `struct hinic_qp` combines one SQ and one RQ with a QP id.
- Constants define SQ/RQ WQEBB sizes, page sizes, depths, queue-depth limits, and fixed RX buffer size/index.
- Prototypes cover QP context preparation, SQ/RQ lifecycle, WQE operations, doorbells, task offloads, and SGE extraction.

## Control Flow

- IO setup allocates WQs, then initializes `struct hinic_qp` members through `hinic_init_sq` and `hinic_init_rq`.
- QP context preparation functions declared here are used before writing queue contexts to hardware.
- TX datapath uses SQ WQE get/prepare/write/doorbell/read/put helpers.
- RX datapath uses RQ WQE get/prepare/write/update/read/put helpers and CQE-backed SGE extraction.

## Dependencies

- Includes kernel, PCI, sizes, sk_buff, common, HWIF, WQE, WQ, and QP context headers.
- Depends on WQE definitions for task/offload/control structs and SGE layouts.
- Used by IO/device code and by TX/RX datapath sources outside this file set.

## Integration Points

- `hinic_hw_io.h` embeds arrays of `struct hinic_wq` and `struct hinic_qp` that are initialized through these APIs.
- `hinic_hw_dev.c` returns `struct hinic_sq` and `struct hinic_rq` pointers to higher layers.
- Doorbell bitfield macros pair with `hinic_sq_write_db` implementation in `hinic_hw_qp.c`.
- RX buffer size constants are also used by firmware-context and HW IO-context setup.

## Risks

- Queue depth/page-size constants are hardware-facing and must align with WQ allocation and firmware context programming.
- `HINIC_RX_BUF_SZ` and `HINIC_RX_BUF_SZ_IDX` must remain synchronized.
- SQ/RQ structures expose raw saved SKB and DMA arrays, so lifecycle order is important.
- Doorbell bitfield definitions are ABI-sensitive and are used without runtime validation.

## Test/Build Signals

- Build signal: all declared SQ/RQ APIs must match definitions in `hinic_hw_qp.c` and callers in IO/TX/RX code.
- Runtime signal: initialized SQ/RQ structures should contain valid WQ, IRQ/MSI-X, DMA, and doorbell state before packet submission.
- Hardware signal: RX buffer size index and QP context data should match firmware expectations during IO bring-up.
