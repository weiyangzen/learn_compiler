# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_singleq_txrx.c

## Purpose
`idpf_singleq_txrx.c` implements the IDPF single-queue Tx/Rx datapath. It builds base-mode Tx descriptors, handles checksum/TSO/tunnel offloads, maps and unmaps DMA buffers, cleans Tx completions, replenishes Rx buffers, processes Rx descriptors through libeth/XDP, updates queue statistics, and provides the single-queue NAPI poll routine.

## Important APIs/Data Structures
The primary public datapath functions are `idpf_tx_singleq_frame()`, `idpf_rx_singleq_buf_hw_alloc_all()`, and `idpf_vport_singleq_napi_poll()`. Internal helpers operate on `struct idpf_tx_queue`, `struct idpf_rx_queue`, `struct idpf_q_vector`, `struct idpf_tx_buf`, `struct idpf_tx_offload_params`, `struct idpf_base_tx_desc`, `struct idpf_base_tx_ctx_desc`, and `union virtchnl2_rx_desc`.

The file uses descriptor definitions from `idpf_lan_txrx.h`, virtchnl2 Rx descriptor formats, libeth queue/page-pool/XDP helpers, `netdev_queue` Byte Queue Limits APIs, DMA mapping APIs, and u64 queue stats.

## Control Flow
Tx starts in `idpf_tx_singleq_frame()`: it estimates needed descriptors, stops the subqueue if insufficient descriptors remain, identifies IPv4/IPv6 protocol, computes TSO and checksum offload metadata, optionally emits a context descriptor, records the first Tx buffer, calculates packet/byte accounting, and calls `idpf_tx_singleq_map()`. Mapping DMA-maps skb linear data and fragments, splits segments larger than hardware limits, fills descriptor DMA addresses and qword command/offset/size fields, marks the final descriptor with RS/EOP, updates BQL, and rings the hardware tail. DMA map failure unwinds already mapped buffers and updates the tail.

Tx cleaning walks from `next_to_clean`, skips context descriptors, checks the RS/EOP descriptor done bit, completes and unmaps all buffers for a packet with libeth, updates queue stats, advances `next_to_clean`, and wakes the stopped netdev queue when enough descriptors are free.

Rx cleaning reads descriptors up to the NAPI budget, waits for DD, uses `dma_rmb()`, extracts packet length and ptype from base or flex descriptors, attaches page-pool data to an on-stack libeth XDP buffer, handles multi-buffer non-EOP continuation, drops hardware-error packets, runs the pass path to build/process the skb, replenishes buffers, updates stats, and saves partial XDP state. NAPI distributes budget across Rx and Tx queues, programs writeback-on-ITR if not complete, or completes NAPI and re-enables interrupts.

## Dependencies
This file includes `<net/libeth/xdp.h>` and `idpf.h`. It depends on helper functions/macros from the broader IDPF driver such as `idpf_tso()`, `idpf_tx_res_count_required()`, `idpf_tx_drop_skb()`, `idpf_tx_singleq_build_ctob()`, `idpf_tx_buf_hw_update()`, interrupt helpers, queue flags, and ring index macros. It depends on queue resources initialized and enabled by `idpf_lib.c`.

## Integration Points
`idpf_lib.c` installs `idpf_tx_start` as `.ndo_start_xmit`; that path dispatches to this single-queue transmit function when the negotiated queue model is single queue. Queue allocation/init code supplies descriptor rings, Tx/Rx buffer arrays, page pools, descriptor IDs, tail MMIO pointers, and q_vectors. Ettool stats aggregate counters updated here. XDP integration is through libeth XDP buffer processing and XDP RxQ metadata initialized by vport open.

## Risks
Descriptor and Tx buffer rings must remain exactly synchronized, especially around context descriptors, large DMA segment splitting, wraparound, and DMA-map error unwind. Checksum offload rejects unsupported TSO combinations but falls back to `skb_checksum_help()` for non-TSO unsupported L4 cases. Rx assumes unused descriptors have zeroed status/length fields and that packet split is not used in single queue. Budget division across queues can give each queue at least one packet, so large queue counts affect fairness and latency. Any mismatch between `rxdids` and descriptor extraction/checksum/hash paths can corrupt skb metadata.

## Test/Build Signals
Build signals include successful compilation against libeth and virtchnl2 descriptor definitions. Runtime signals include clean Tx/Rx traffic on single-queue mode, BQL queue wake/stop behavior, no DMA API warnings, correct checksum offload for IPv4/IPv6 TCP/UDP/SCTP, TSO and tunnel offload tests, Rx hash reporting, XDP pass/drop behavior, NAPI completion/interrupt re-enable behavior, and stable ethtool per-queue packet/byte/error counters.
