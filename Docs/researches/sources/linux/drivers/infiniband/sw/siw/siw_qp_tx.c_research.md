# Research: sources/linux/drivers/infiniband/sw/siw/siw_qp_tx.c

## Purpose
`siw_qp_tx.c` implements the transmit side of SIW. It converts active SQ/IRQ WQEs into MPA/DDP/RDMAP FPDUs, validates outbound SGEs, handles inline and zero-copy payload transfer to TCP, computes CRC/trailer data, processes local fast-register/invalidate operations, completes signalled work, and runs per-CPU TX kthreads that resume paused SQ processing.

## Important APIs/Data Structures
- `siw_qp_sq_process()` is the core SQ processor called from user context or SIW TX threads.
- Packet preparation helpers include `siw_qp_prepare_tx()`, `siw_prepare_fpdu()`, and `siw_update_tcpseg()`.
- TCP output helpers include `siw_tx_ctrl()`, `siw_tx_hdt()`, `siw_tcp_sendpages()`, and `siw_0copy_tx()`.
- Memory helpers `siw_get_page()`, `siw_get_pblpage()`, `siw_try_1seg()`, and `siw_check_sgl_tx()` prepare data sources for copy, inline, PBL, or user-page transmit.
- Local operations are handled by `siw_fastreg_mr()` and `siw_qp_sq_proc_local()`.
- TX thread APIs `siw_create_tx_threads()`, `siw_stop_tx_threads()`, `siw_run_sq()`, and `siw_sq_start()` provide asynchronous retry after TCP backpressure.

## Control Flow
When `siw_qp_sq_process()` sees a queued WQE, it validates memory and initializes transmit state. Short packets or small inline payloads may be assembled as one complete FPDU and sent through `siw_tx_ctrl()`. Larger payloads are split by `siw_prepare_fpdu()` according to TCP segment size, then `siw_tx_hdt()` sends header, data pages or vectors, padding, and trailer. If TCP returns partial progress or `-EAGAIN`, TX state stores control bytes sent, SGE index/offset, PBL index, and remaining bytes so later `siw_sq_start()` can resume.

READ and READ_LOCAL_INV produce RREQ control packets and wait for ORQ completion. SEND/WRITE/READ_RESPONSE carry payload and release memory refs on completion. REG_MR and LOCAL_INV are local operations that update memory state and may generate completions without wire traffic. TX failures initialize TERMINATE, drop the CM connection, complete failed WQEs with local QP operation error, and report QP events.

Per-CPU TX threads wait on lockless active lists. `siw_sq_start()` krefs the QP, appends it to the CPU list, and wakes the worker. Workers reverse the list for fairness and call `siw_sq_resume()`, which read-locks QP state and reruns SQ processing if still RTS.

## Dependencies
The file depends on Linux TCP send internals, `MSG_SPLICE_PAGES`, highmem local mapping, kthreads, per-CPU state, lockless lists, RDMA verbs, SIW memory checking, and shared QP/CRC/protocol definitions. It also consumes global `siw_tx_thread[]` and TX CPU selection from `siw_main.c`.

## Integration Points
`siw_qp.c` selects active WQEs and calls `siw_sq_start()` or `siw_qp_sq_process()`. `siw_qp_rx.c` queues READ_RESPONSE work into IRQ for this file to send. `siw_verbs.c` posts SQEs and can call the processor directly for user QPs. `siw_mem.c` validates and pins memory referenced by outbound SGLs. `siw_main.c` starts and stops TX threads.

## Risks
Partial TCP sends require exact state preservation across header, data, and trailer phases; mistakes can duplicate or skip bytes and break CRC. Zero-copy sends rely on user buffers remaining stable for TCP retransmission, so the code restricts it to non-signalled large WRs but still carries protocol risk. Page mapping/unmapping order must follow `kmap_local_page()` rules. The MAX_ARRAY iovec/page limit can reject heavily fragmented SGEs. TX worker QP references must pair with `siw_qp_put()` even on stop/drain paths.

## Test/Build Signals
Build signals include compatibility with current TCP sendpage/sendmsg APIs and `MSG_SPLICE_PAGES`. Runtime signals include small inline SEND/WRITE, multi-segment large sends, zero-copy and copied paths, TCP backpressure resume, GSO segment sizing, READ request and READ_RESPONSE processing, fast-register and local invalidate completions, TX thread startup/stop, CPU hotplug fallback, and CRC correctness across fragmented FPDUs.
