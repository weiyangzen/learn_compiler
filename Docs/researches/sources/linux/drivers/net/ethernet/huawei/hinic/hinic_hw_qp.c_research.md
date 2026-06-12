# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_hw_qp.c

## Purpose

This file implements HiNIC send and receive queue-pair helpers. It prepares SQ/RQ hardware contexts, initializes/cleans SQ and RQ software resources, formats SQ/RQ WQEs, manages saved SKB arrays, reads completions, writes SQ doorbells, and updates RQ producer indices.

## Important APIs/Data Structures

- Context APIs are `hinic_qp_prepare_header`, `hinic_sq_prepare_ctxt`, and `hinic_rq_prepare_ctxt`.
- Queue lifecycle APIs are `hinic_init_sq`, `hinic_clean_sq`, `hinic_init_rq`, and `hinic_clean_rq`.
- SQ APIs include free-space query, task offload setters, WQE preparation/get/write/read/put, doorbell write, and SGE extraction.
- RQ APIs include free-space query, WQE get/write/read/read-next/put, SGE extraction, WQE preparation, and PI update.
- `struct hinic_sq`, `struct hinic_rq`, and WQE/context structures from included headers are the central data structures.

## Control Flow

- IO creation allocates WQs, then calls `hinic_init_sq` and `hinic_init_rq` to attach WQs, IRQ/MSI-X entries, CI/PI DMA memory, doorbells, saved SKB arrays, CQEs, and RQ PI memory.
- Context preparation reads WQ page/block addresses and producer/consumer indices, encodes PFNs and queue attributes, and converts context blocks to big-endian form for firmware.
- TX callers reserve an SQ WQE, call `hinic_sq_prepare_wqe` and task offload setters, write the WQE with saved SKB state, and ring the SQ doorbell.
- TX completion code reads SQ WQEs, recovers saved SKBs and SGEs, computes WQE size from control fields when needed, and releases WQ entries.
- RX code prepares RQ WQEs with CQE DMA SGEs, reads WQEs only after CQE RXDONE is set, extracts packet SGE length from CQE, clears RXDONE, releases WQ entries, and updates PI.

## Dependencies

- Uses WQ accessors and endian helpers from the WQ/common layers.
- Uses WQE layout definitions and QP context bitfields from included HINIC headers.
- Uses PCI coherent DMA for RQ CQEs and PI memory.
- Uses sk_buff pointers for saved TX/RX packet ownership.
- Uses memory barriers around doorbell writes and RXDONE clearing.

## Integration Points

- `hinic_hw_io.c` calls QP initialization and context-preparation functions while creating hardware QPs.
- TX and RX datapath code use the exported SQ/RQ WQE helpers to submit and complete packets.
- `hinic_hw_dev.c` exposes initialized SQ/RQ pointers through hardware-device accessors.
- Doorbell encoding uses IO-layer constants for data path and SQ doorbell type.

## Risks

- SQ doorbell writes must occur after WQE writes, enforced by a write barrier.
- Saved SKB arrays are indexed by WQ producer/consumer indices; incorrect index masking can leak or free wrong SKBs.
- RQ completion depends on coherent CQE status and explicit RXDONE clearing before releasing the WQE.
- Context PFN calculations differ between single-page and multi-page WQs.
- Offload task setters manipulate packed bitfields and must match the WQE ABI expected by hardware.

## Test/Build Signals

- Build signal: QP code must compile with WQE, WQ, context, HWIF, and IO definitions.
- Initialization signal: SQ allocates saved SKB array; RQ allocates saved SKB array, per-entry CQEs, and PI DMA memory.
- Runtime signal: TX/RX free-WQEBB counts remain positive, SQ completions recover saved SKBs, and RQ reads only proceed when RXDONE is set.
- Hardware signal: SQ/RQ contexts generated here should be accepted by CMDQ context programming in IO setup.
