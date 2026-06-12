# Research: sources/linux/drivers/infiniband/hw/hfi1/verbs_txreq.h

## Purpose
This header defines the HFI1 verbs transmit request wrapper used to bind an SDMA transmit request to RDMA verbs state. It provides allocation helpers for fast-path send processing and exposes lifecycle functions for the verbs transmit request cache.

## Important APIs/Data Structures
- `struct verbs_txreq` embeds `struct hfi1_sdma_header` and `struct sdma_txreq`, then records the owning `rvt_qp`, current `rvt_swqe`, optional memory region, SGE state, SDMA engine, send context, and header/current packet sizing.
- `get_txreq()` allocates from `dev->verbs_txreq_cache` with `GFP_ATOMIC | __GFP_NOWARN`, falls back to `__get_txreq()`, and initializes fields derived from `qp->priv`.
- `get_waiting_verbs_txreq()` converts an `iowait_work` queued SDMA request back to `struct verbs_txreq`.
- `verbs_txreq_queued()` wraps `iowait_packet_queued()`.
- External lifecycle APIs are `hfi1_put_txreq()`, `verbs_txreq_init()`, and `verbs_txreq_exit()`.

## Control Flow
The normal allocation path enters `get_txreq()` while holding `qp->slock`, performs a cache allocation, and only takes the slow path if the atomic allocation fails. Successful requests are stamped with the QP, private SDMA engine, send context, header type, zero descriptors, and clear flags before callers populate packet-specific details. Waiting I/O work can later recover the containing verbs request from the queued `sdma_txreq`.

## Dependencies
The file depends on HFI1/RVT types from `verbs.h`, SDMA request definitions from `sdma_txreq.h`, and wait-queue helpers from `iowait.h`. It also depends on the device cache member `verbs_txreq_cache` and QP private members `s_sde`, `s_sendcontext`, and `hdr_type`.

## Integration Points
This header is consumed by HFI1 verbs send code that needs a small, cache-backed object tying software work queue entries to SDMA descriptors. The `__must_hold(&qp->slock)` annotation documents lock coupling with QP send state, while `iowait` integration allows transmit requests to move through wait/retry queues.

## Risks
The fast path runs in atomic context, so allocation failure must be handled cleanly by the slow path. The helper assumes `qp->priv` is a valid `struct hfi1_qp_priv`; mismatched QP setup would corrupt transmit context. Reusing requests requires `hfi1_put_txreq()` to clear or release any packet-specific resources not reset by `get_txreq()`.

## Test/Build Signals
Build coverage comes from HFI1 driver compilation and type checking against RVT, SDMA, and iowait headers. Runtime signals include successful send traffic, absence of SDMA descriptor leaks, and correct recovery from allocation pressure where `__get_txreq()` is exercised.
