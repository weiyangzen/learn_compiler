# Research: sources/linux/drivers/infiniband/hw/irdma/uk.c

## Purpose
`uk.c` implements the shared user-kernel work-queue and completion-queue engine for IRDMA. It formats send, receive, SRQ, inline, atomic, memory-window, invalidate, and NOP WQEs; manages SQ/RQ/SRQ/CQ ring movement and polarity; polls CQEs; and computes hardware queue depths and WQE sizes.

## Important APIs and Data Structures
The public APIs implemented here match prototypes in `user.h`: `irdma_qp_get_next_send_wqe`, `irdma_qp_get_next_recv_wqe`, `irdma_srq_get_next_recv_wqe`, `irdma_uk_rdma_write`, `irdma_uk_rdma_read`, `irdma_uk_send`, `irdma_uk_inline_rdma_write`, `irdma_uk_inline_send`, atomic operations, `irdma_uk_stag_local_invalidate`, `irdma_uk_post_receive`, `irdma_uk_srq_post_receive`, CQ init/poll/resize/notify helpers, QP/SRQ init helpers, depth/shift calculators, `irdma_nop`, and fragment-count conversion helpers.

Important data structures are `struct irdma_qp_uk`, `struct irdma_cq_uk`, `struct irdma_srq_uk`, `struct irdma_post_sq_info`, `struct irdma_post_rq_info`, `struct irdma_cq_poll_info`, `struct irdma_wqe_uk_ops`, and hardware queue elements such as `struct irdma_qp_quanta` and `struct irdma_cqe`.

## Control Flow
SQ posting begins by validating SGE/inline limits, calculating total payload and WQE quanta, then calling `irdma_qp_get_next_send_wqe`. That routine verifies ring space, inserts NOP padding when a WQE would cross a hardware SQ chunk boundary, toggles polarity at wrap, advances the head by quanta, and records work-request tracking metadata. Operation-specific functions then write fragments or inline bytes, set remote address/STAG/QKey/AH/opcode/fence/signaled fields, issue `dma_wmb`, set the valid header, and optionally ring the QP doorbell.

RQ and SRQ posting use `irdma_qp_get_next_recv_wqe` or `irdma_srq_get_next_recv_wqe`, validate fragment counts, write SGEs and valid padding fragments for newer hardware, update WRID tracking or SRQ shadow state, and publish the WQE after a memory barrier. CQ polling reads the current CQE valid bit, handles optional extended CQEs, extracts immediate data, VLAN/source-MAC metadata, QP context, QP id, source QPN, op type, completion status, and payload length, then advances the relevant SQ/RQ/SRQ and CQ rings. Flush completions can park the CQ head to synthesize software completions for remaining WQEs on older hardware.

Initialization flow sets generation-specific WQE operation callbacks, ring sizes, polarity defaults, work-request tracking arrays, max fragment counts, receive WQE multipliers, and optional connection-reserved WQEs. Depth helpers round requested queue sizes up to hardware powers-of-two and enforce min/max quanta.

## Dependencies
The file includes `osdep.h`, `defs.h`, `user.h`, and `irdma.h`. It depends on ring macros, descriptor bit masks, `set_64bit_val`/`get_64bit_val`, MMIO `writel`, Linux memory barriers, InfiniBand SGE layout, spinlocks for SRQ tail updates, and hardware attribute fields such as `hw_rev`, `max_hw_sq_chunk`, `max_hw_wq_frags`, and queue-depth limits.

## Integration Points
Higher-level verbs code builds `irdma_post_sq_info` and `irdma_post_rq_info` and delegates descriptor construction to this file. `type.h` embeds `irdma_qp_uk`, `irdma_cq_uk`, and `irdma_srq_uk` inside full software-context objects. PUDA uses the queue-posting primitives and work-request tracking shape for internal QPs. Completion polling feeds upper layers through `struct irdma_cq_poll_info`.

## Risks
This file is correctness-critical because it writes hardware-visible descriptors directly. Risks include ring overrun/underrun, incorrect polarity toggling, missing barriers before valid bits, bad quanta calculations, fragment padding errors on Gen2/Gen3, Gen1 layout mismatches, and invalid flush synthesis that could lose or duplicate completions. CQ polling dereferences completion contexts as QP pointers and must handle destroy-pending state carefully. Inline copy code relies on unusual descriptor byte layouts and valid markers.

## Test/Build Signals
Build coverage should include all hardware-generation branches and operation prototypes. Runtime validation should cover RDMA read/write, send with and without immediate data, inline send/write size boundaries, atomics, local invalidate, RQ and SRQ receive posting, CQ polling with regular and extended CQEs, UD VLAN/source-MAC metadata, flush completions, unsignaled WQEs, queue wrap/polarity changes, NOP chunk padding, queue resize/notification, and min/max queue-depth calculations.
