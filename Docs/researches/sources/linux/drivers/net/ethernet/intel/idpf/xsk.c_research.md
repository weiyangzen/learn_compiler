# Research: sources/linux/drivers/net/ethernet/intel/idpf/xsk.c

## Purpose
This file implements IDPF AF_XDP zero-copy support. It binds XSK pools to RX, RX buffer, XDP TX, and TX completion queues; refills split RX buffer queues from UMEM; polls XSK RX descriptors through the XDP program path; completes and transmits XSK TX descriptors; and handles pool setup plus user-space wakeups.

## Important APIs and Data Structures
- Queue setup APIs: `idpf_xsk_setup_queue()`, `idpf_xsk_clear_queue()`, and `idpf_xsk_init_wakeup()` connect queue objects to `struct xsk_buff_pool` and libeth wakeup state.
- TX APIs: `idpf_xsksq_clean()`, `idpf_xsk_xmit()`, `idpf_xsksq_complete()`, `idpf_xsk_tx_prep()`, and `idpf_xsk_xmit_prep()` coordinate XSK TX completion, descriptor budgeting, and bulk transmit.
- RX/fill APIs: `idpf_xskfq_init()`, `idpf_xskfq_rel()`, `idpf_xskrq_poll()`, `idpf_xskfq_refill()`, and `idpf_xskfqe_init()` manage fill queue entries backed by `struct libeth_xskfq` and split queue descriptors.
- Configuration APIs: `idpf_xsk_pool_setup()` validates pool geometry and attaches/detaches pools; `idpf_xsk_wakeup()` routes socket wakeups to the queue vector.
- Key structures include `struct idpf_rx_queue`, `struct idpf_buf_queue`, `struct idpf_tx_queue`, `struct idpf_compl_queue`, `struct idpf_q_vector`, `struct xsk_buff_pool`, `struct libeth_xdpsq`, and the local `struct idpf_xskfq_refill_set`.

## Control Flow
Setup starts in `idpf_xsk_setup_queue()`, which exits unless XDP is enabled and dispatches by `virtchnl2_queue_type`. RX queues use their queue index as the XSK pool id; split buffer queues search the default RX queue-group resources to map a buffer queue back to the owning RX queue id; XDP TX and completion queues calculate the socket queue id by subtracting `xdp_txq_offset`.

TX completion first polls hardware-visible completions through `idpf_xdpsq_poll()`. If no XDP frames are mixed into the queue, the fast path advances `next_to_clean` and reports all completed frames to `xsk_tx_completed()`. If native XDP frames are present, the slow path walks each completed SQE, either returns XDP frames through `libeth_xdp_complete_tx()` or counts XSK frames, then updates pending counters.

RX polling in `idpf_xskrq_poll()` clears need-wakeup, loops descriptors until budget or generation mismatch, maps descriptor buffer queue and buffer id, turns the stored XSK buffer into an XDP buffer with `libeth_xsk_process_buff()`, and runs the XDP/XSK pass/finalize helpers only on EOP. After polling, it refills each touched buffer queue and updates RX packet/byte stats.

Pool setup validates frame-size alignment to `LIBETH_RX_BUF_STRIDE`; if the vport is running with XDP enabled, it disables the queue pair, calls `libeth_xsk_setup_pool()`, and reenables the queue pair, unwinding the pool on reenable failure. Wakeup checks control-lock, link, XDP TX availability, and vector/socket queue presence before calling `libeth_xsk_wakeup()`.

## Dependencies
This file depends on libeth XSK/XDP helpers, the IDPF queue state macros, IDPF XDP helper callbacks such as `idpf_xdp_tx_xmit()` and `idpf_rx_process_skb_fields()`, Virtchnl2 queue type values, split queue descriptor layouts, and kernel AF_XDP APIs such as `xsk_get_pool_from_qid()`, `xsk_tx_completed()`, and need-wakeup helpers.

## Integration Points
The file is called from IDPF queue allocation/setup and teardown code, NAPI RX polling for XSK queues, XDP TX paths, netdev BPF XSK pool setup, and the netdev XSK wakeup operation. It also integrates with queue-pair switching via `idpf_qp_switch()` when changing pools on a running vport.

## Risks
- The buffer queue to socket queue mapping in `idpf_xsk_setup_bufq()` relies on default queue-vector resources and the first RX queue set in a group; a future queue layout change could bind the wrong pool.
- TX budgeting uses `min(free - 1, xsksq->thresh)`; if pending accounting is corrupted, underflow or stalled transmit could follow.
- RX refill failure sets need-wakeup only for pools using wakeup mode; non-wakeup users receive a budget return to force repolling.
- Mixed XDP and XSK TX completion requires accurate `sqe->type` and `xdp_tx` accounting; mistakes leak frames or double-complete.
- Pool replacement temporarily disables queue pairs and must unwind correctly when reenabling fails.

## Test and Build Signals
Build coverage requires `xsk.c` to compile with `net/libeth/xsk.h`, IDPF queue structs, and Virtchnl2 descriptor definitions. Runtime signals are successful AF_XDP bind/unbind, aligned-frame validation errors through extack, XSK RX/TX traffic, need-wakeup behavior, queue-pair restart success, and absence of RX refill or TX completion leaks under XDP redirect/pass/drop mixes.
