# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_srq.c

## Purpose
This file implements shared receive queue allocation, firmware context setup, modify/query, event delivery, receive posting, WQE recycling, and SRQ table management.

## Important APIs and Data Structures
Firmware contexts are `struct mthca_tavor_srq_context` and `struct mthca_arbel_srq_context`. Important APIs are `mthca_alloc_srq()`, `mthca_free_srq()`, `mthca_modify_srq()`, `mthca_query_srq()`, `mthca_srq_event()`, `mthca_free_srq_wqe()`, `mthca_tavor_post_srq_recv()`, `mthca_arbel_post_srq_recv()`, `mthca_max_srq_sge()`, and table init/cleanup.

## Control Flow
Allocation validates requested WR/SGE limits, adjusts `max` for the spare WQE, computes descriptor stride, allocates an SRQN, maps mem-free table chunks and a DB record if needed, allocates kernel WQE buffers, initializes the free-list links, fills the device-specific context, calls `mthca_SW2HW_SRQ()`, and inserts the SRQ into the lookup array. Posting removes WQEs from the free list, fills data segments and WR IDs, and rings a Tavor receive doorbell or updates an Arbel DB counter. Completion handling elsewhere returns WQEs with `mthca_free_srq_wqe()`.

## Dependencies
The file depends on MTHCA command, mem-free, WQE, buffer, allocator, and RDMA uverbs helpers. It uses spinlocks for post/free-list paths and wait queues for destroy synchronization.

## Integration Points
Provider SRQ callbacks call these functions when SRQ capability is enabled. QP modify embeds SRQN in QP context for QPs attached to an SRQ. CQ cleanup and completion paths return WQEs through `mthca_free_srq_wqe()`.

## Risks
The free-list uses the `imm` field inside WQEs, which is safe only under the stated assumptions. Off-by-one handling of the spare WQE differs between mem-free and Tavor paths. Destroy waits on async references; missing refcount drops would hang teardown. Userspace SRQs rely on userspace-owned buffers and DB mapping rather than kernel buffer cleanup.

## Test and Build Signals
Tests should create/query/modify/destroy SRQs, post receive chains until full, consume completions and recycle WQEs, and run both Tavor and Arbel paths. Build coverage requires `MTHCA_FLAG_SRQ` capable configurations.
