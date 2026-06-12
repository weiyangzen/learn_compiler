# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_datapath.c

## Purpose
`ionic_datapath.c` implements the fast-path verbs operations for the AMD Pensando Ionic RoCE HCA driver. It translates RDMA core send/receive work requests into Ionic WQEs, rings SQ/RQ/CQ doorbells, polls CQEs into `struct ib_wc`, handles CQ notification arming, and drains outstanding work with flush completions when queues enter error/flush state.

## Important APIs/Data Structures
The exported verbs entry points are `ionic_post_send()`, `ionic_post_recv()`, `ionic_poll_cq()`, and `ionic_req_notify_cq()`, all wired into `ib_device_ops` by `ionic_ibdev.c`. Internal helpers include `ionic_next_cqe()`, `ionic_poll_recv()`, `ionic_poll_send()`, `ionic_poll_vcq_cq()`, `ionic_prep_one_rc()`, `ionic_prep_one_ud()`, and `ionic_prep_recv()`.

The file is centered on `struct ionic_qp`, `struct ionic_cq`, `struct ionic_vcq`, `struct ionic_queue`, `struct ionic_v1_cqe`, `struct ionic_v1_wqe`, `struct ionic_sq_meta`, and `struct ionic_rq_meta`. SQ metadata stores `wrid`, length, opcode, completion status, signal/local-completion markers, and MSN sequence state. RQ metadata forms a free list and records receive `wrid`. CQ state tracks color, credit, armed producer indices, polling/flush lists, and a lock.

## Control Flow
Receive and send posting enter through the public verbs callbacks, select the per-UDMA CQ with `to_ionic_vcq_cq()`, validate QP state and queue presence, take SQ/RQ locks, prepare one or more WQEs, then reserve CQ credits and ring the hardware doorbell. `ionic_post_send_common()` dispatches RC/UC-like operations through `ionic_prep_one_rc()` and UD/GSI sends through `ionic_prep_one_ud()`. `ionic_post_recv_common()` prepares receive WQEs and maintains the RQ metadata free list.

Polling alternates across VCQ child CQs using `poll_idx` and `udma_mask`. `ionic_poll_vcq_cq()` consumes flush lists first or along with hardware CQEs, decodes CQE type and QID, looks up QPs, converts device status through `ionic_to_ib_status()`, releases metadata, cleans CQEs, updates color on wrap, and replenishes CQ credit. Flush paths synthesize `IB_WC_WR_FLUSH_ERR` completions from still-posted SQ/RQ entries.

CQ notification increments the relevant arm producer (`arm_any_prod` or `arm_sol_prod`), syncs CQ credit, rings a CQ doorbell with `IONIC_CQ_RING_ARM` or `IONIC_CQ_RING_SOL`, and returns a missed-event hint when requested.

## Dependencies
This file depends on RDMA core types from `<rdma/ib_addr.h>` and `<rdma/ib_user_verbs.h>`, Ionic firmware ABI definitions from `ionic_fw.h`, driver state from `ionic_ibdev.h`, queue helpers from `ionic_queue.h`, and doorbell fields from the net Ionic headers included transitively. It relies on DMA ordering with `dma_rmb()` before consuming CQE contents and uses kernel spinlocks/list primitives for concurrency.

## Integration Points
The primary integration is with `ib_device_ops` in `ionic_ibdev.c`. Control-path code creates/destroys QPs and CQs and fills the queues/metadata consumed here. `ionic_fw.h` supplies WQE/CQE layouts, opcodes, status conversion, and sizing helpers. `ionic_queue.h` supplies ring indexing, depth, and doorbell composition. The net Ionic LIF configuration provides queue types and the doorbell page used by `ionic_dbell_ring()`.

## Risks
The implementation is sensitive to producer/consumer wrap, CQ color, and CQ credit accounting. Any mismatch between posted metadata and CQE `wqe_id` is treated as an I/O error. Inline data copies from user-provided SGE addresses assume caller context permits direct access. Queue flush races are controlled by CQ and QP locks, but the interactions between hardware CQEs, software flush lists, and completion callbacks are complex. Firmware ABI version differences are hidden behind `IONIC_OP()`, so opcode drift can silently corrupt WQEs if the capability fields are wrong.

## Test/Build Signals
Compile coverage requires the Ionic RDMA objects to build with RDMA core headers and the net Ionic namespace. Useful runtime signals are successful `post_send`/`post_recv` on RC and UD QPs, CQ polling that returns correct `wr_id`, opcode, byte length, immediate data, and vendor error mappings, CQ notification missed-event behavior, and QP error teardown producing flush completions without metadata warnings.
