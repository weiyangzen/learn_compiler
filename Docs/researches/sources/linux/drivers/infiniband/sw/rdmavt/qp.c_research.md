# Research: sources/linux/drivers/infiniband/sw/rdmavt/qp.c

## Purpose
`qp.c` implements the RDMAVT queue pair core: QP number allocation, QP hash lookup/lifetime, create/modify/query/destroy verbs, send and receive posting, shared receive posting, RC retry/RNR timers, receive WQE consumption, send completions, SGE copying, QP iteration, and local RC/UC loopback. It is the main verbs transport state machine used by lower-level RDMAVT drivers.

## Important APIs/Data Structures
Key exported APIs include `rvt_driver_qp_init`, `rvt_qp_exit`, `rvt_create_qp`, `rvt_modify_qp`, `rvt_destroy_qp`, `rvt_query_qp`, `rvt_post_recv`, `rvt_post_send`, `rvt_post_srq_recv`, `rvt_get_rwqe`, `rvt_comm_est`, `rvt_rc_error`, timer helpers, `rvt_send_complete`, `rvt_copy_sge`, and `rvt_ruc_loopback`. Important state lives in `struct rvt_qp`, `struct rvt_qpn_table`, `struct rvt_rq`, `struct rvt_swqe`, `struct rvt_rwqe`, `struct rvt_sge_state`, and driver callback tables in `rvt_dev_info::driver_f`.

## Control Flow
Driver initialization allocates a QP hash table, initializes QPN bitmap state, and validates mandatory driver callbacks. QP creation validates caps and type, allocates send and receive queues, creates RC ack queues and timers, obtains driver-private QP storage, maps user queues when requested, and initializes QP state. Modification validates IB state transitions and attributes, may reset/error the QP, updates PSNs, addressing, retry counters, MTU, and access flags, and inserts QPs into lookup tables when entering INIT from RESET. Posting send WRs validates opcode support through `post_parms`, pins SGEs, handles fast-reg/local-invalidate special cases, assigns PSNs, optionally calls driver `setup_wqe`, advances the SQ, and schedules sending. Receive posting pushes `rvt_rwqe` entries to a circular RQ; receive consumption validates lkeys and raises SRQ limit events. Error/reset paths stop timers and queues, drain/flushing completions, drop MR refs, remove hash entries, and notify drivers.

## Dependencies
This file depends on RDMA core verbs types, `rdmavt_qp.h`, `rdma_vt.h`, MR/lkey helpers, CQ completion helpers, mmap helpers, multicast cleanup, AH validation, tracepoints from `trace_qp.h`, `trace_rc.h`, and `trace_tx.h`, Linux timers/hrtimers, RCU, spinlocks, vmalloc/kzalloc, and architecture copy/cache helpers.

## Integration Points
The file is wired into `rvt_dev_ops` through `vt.c`. Lower drivers integrate through callbacks such as `qp_priv_alloc`, `notify_qp_reset`, `schedule_send`, `do_send`, `setup_wqe`, `notify_restart_rc`, `flush_qp_waiters`, `quiesce_qp`, and MTU conversion hooks. It integrates with CQ code through `rvt_cq_enter`/`rvt_recv_cq`, with MR code through lkey/rkey validation and MR ref management, with mmap code for user RQ/SRQ buffers, and with multicast cleanup during QP exit.

## Risks
The critical risks are concurrency and lifetime bugs: QP hash entries are RCU protected, refcounts guard destruction, and multiple locks (`r_lock`, `s_lock`, `s_hlock`, RQ locks) must be taken in expected order. User-mapped queue heads/tails are explicitly sanitized, but mistakes around head/tail release/acquire barriers could corrupt queues. Local operations are processed partly at post time and partly through completions, so ordering with fences and `local_ops_pending` is fragile. Loopback mixes requester and responder locks, MR refs, and error transitions, making it a high-risk path.

## Test/Build Signals
Build coverage comes from compiling RDMAVT users with this translation unit and tracepoint definitions. Runtime signals include QP create/modify/destroy verbs, posting send/recv on RC/UC/UD, SQ/RQ overflow tests, SRQ limit tests, RNR/retry timeout behavior, QP error flush completions, loopback RDMA/send/atomic operations, and debug traces `rvt_qpinsert`, `rvt_qpremove`, `rvt_rnrnak_*`, `rvt_rc_timeout`, and `rvt_post_one_wr`.
