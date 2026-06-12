# Research: sources/linux/include/rdma/rdmavt_qp.h

## Purpose
`rdmavt_qp.h` defines the queue-pair, send/receive work queue, multicast, QPN allocation, and helper APIs used by the RDMA Verbs Transport (rvt) core. It is the main shared contract between rdmavt core code and low-level drivers that implement InfiniBand-style QP behavior.

## Important APIs/Data Structures
Key data structures are `struct rvt_qp`, `struct rvt_swqe`, `struct rvt_rq`, `struct rvt_krwq`, `struct rvt_ack_entry`, `struct rvt_srq`, `struct rvt_qpn_table`, `struct rvt_qp_ibdev`, `struct rvt_mcast`, and `struct rvt_qp_iter`. The QP object embeds `struct ib_qp`, driver-private storage, path attributes, receive state, send state, timers, work queue indices, ACK tracking, and a final variable-sized receive SGE list.

Important helpers include `ibqp_to_rvtqp()`, `ibsrq_to_rvtsrq()`, `rvt_get_swqe_ptr()`, `rvt_get_rwqe_ptr()`, `rvt_lookup_qpn()`, `rvt_get_qp()`, `rvt_put_qp()`, `rvt_qp_complete_swqe()`, `rvt_recv_cq()`, `rvt_send_cq()`, and `rvt_rc_credit_avail()`. The file also declares transport operations such as `rvt_error_qp()`, `rvt_get_rwqe()`, `rvt_rc_error()`, `rvt_copy_sge()`, `rvt_send_complete()`, and QP iteration helpers.

Constants define receive flags, send wait flags, state-operation masks, QPN namespaces for KDETH/AIP, operation parameter flags, and QPN bitmap geometry. `struct rvt_operation_params` supports table-driven validation and sizing for posted work requests.

## Control Flow
QP send processing is ring based: post-send producers advance `s_head`, send engines consume from `s_tail`/`s_cur`, and completions publish `s_last` with release ordering in `rvt_qp_complete_swqe()`. Receive processing similarly uses circular queue counts through `rvt_get_rq_count()` and the receive queue wrappers.

Reliable connection control flow uses PSN, MSN, ACK queue, retry timers, RNR timers, and credit checks. `rvt_mod_retry_timer_ext()` arms retry timers under `s_lock`; `rvt_rc_credit_avail()` checks SSN credit and sets wait flags if the remote side has not granted enough progress. Completion queue insertion is wrapped so CQ overflow immediately errors the QP.

QP lookup uses special per-port QP0/QP1 pointers for management QPs and an RCU-protected hash table for normal QPNs. Reference management is explicit: callers hold QPs with `rvt_get_qp()` and release via `rvt_put_qp()`, waking the waitqueue at last reference.

## Dependencies
This header depends on RDMA core types from `rdma_vt.h`, `ib_pack.h`, `ib_verbs.h`, `rdmavt_cq.h`, and `rvt-abi.h`, plus kernel allocation, timers, atomics, RCU, spinlocks, waitqueues, and virtual memory helpers. It also assumes memory-region helpers such as `rvt_put_mr()` and AH conversion helpers such as `ibah_to_rvtah()` from surrounding rdmavt headers.

## Integration Points
Low-level rdmavt drivers embed driver-private data through `rvt_qp.priv` and `rvt_swqe.priv`, populate operation tables, use the QPN table through `rvt_qp_ibdev`, and call the declared send/receive/timeout helpers from protocol engines. The file also bridges to IB core objects through embedded `ib_qp`/`ib_srq`, completion queues, address handles, and work completion structures.

## Risks
The main risks are concurrency and layout errors. Several fields are protected by specific locks (`r_lock`, `s_hlock`, `s_lock`, receive queue lock ordering), and helpers use RCU and memory barriers. Misordering reserved-WQE accounting relative to `s_last`, indexing variable-sized WQEs incorrectly, failing to destroy UD AH attributes, or using QP references without the expected RCU/refcount discipline can cause memory corruption, leaks, or protocol failures.

## Test/Build Signals
Build signals include compile-time struct layout assumptions, lockdep assertions in timer and credit helpers, and type coverage from all consumers that include rdmavt QP internals. Runtime signals include QP state transitions, CQ overflow paths that call `rvt_error_qp()`, retry/RNR timer behavior, QPN lookup correctness, multicast attach/detach accounting, and send/receive completion tests under RC/UC/UD workloads.
