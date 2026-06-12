# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_txrx.c

## Purpose
`otx2_txrx.c` is the core datapath for OcteonTX2 NIC RX, TX, XDP, AF_XDP completion handling, timestamping, queue cleanup, and RX/TX enable control. It converts hardware CQEs into SKBs or XDP actions and converts SKBs/XDP frames into NIX SQEs.

## Important APIs/Data Structures
Important public functions include `otx2_napi_handler()`, `otx2_refill_pool_ptrs()`, `otx2_sq_append_skb()`, `otx2_cleanup_rx_cqes()`, `otx2_cleanup_tx_cqes()`, `otx2_rxtx_enable()`, `otx2_free_pending_sqe()`, `otx2_xdp_sqe_add_sg()`, `otx2_read_free_sqe()`, and `otx2_xdp_sq_append_pkt()`. Key structures are `otx2_cq_queue`, `otx2_snd_queue`, `otx2_pool`, `sg_list`, and the NIX descriptors from `otx2_struct.h`.

## Control Flow
NAPI begins in `otx2_napi_handler()`, iterates the CQs attached to a CINT, runs RX CQEs through `otx2_rx_napi_handler()` and TX/XDP completions through `otx2_tx_napi_handler()`, refills RX pools, clears interrupts, and reenables IRQs after completion. RX processing checks parse errors, optionally runs XDP, builds SKB frags from SG entries, assigns hash/mark/timestamp metadata, and submits GRO frags. TX processing builds SQEs in `otx2_sq_append_skb()`, handling descriptor availability, linearization, software TSO fallback, hardware TSO, checksum/VLAN/ext descriptors, PTP timestamp memory descriptors, and hardware flush.

## Dependencies
The file depends on Linux networking, NAPI, page pool, XDP, BPF, TSO, XFRM/IPsec offload, PTP helpers, CN10K helpers, hardware ops in `struct otx2_nic`, and NIX/NPA registers. It includes `otx2_struct.h`, `otx2_txrx.h`, and `otx2_xsk.h`.

## Integration Points
VF, PF, and representor netdev transmit paths call `otx2_sq_append_skb()`. XSK code calls `otx2_xdp_sqe_add_sg()` and `otx2_read_free_sqe()`. QoS SQ teardown calls `otx2_cleanup_tx_cqes()`. TC packet marking is surfaced by copying `parse->match_id` to `skb->mark` when enabled. PTP initialization controls RX/TX timestamp conversion. Representor mode selects representor netdev queues for TX completion accounting.

## Risks
DMA ownership and descriptor accounting are high risk: every RX buffer, XDP frame, SKB fragment, SQE, and CQE must be unmapped, recycled, or returned exactly once. XDP and AF_XDP paths split ownership differently from SKB paths. Queue stop/wake decisions depend on memory barriers and accurate free-SQE counts. PTP and IPsec add special descriptor layouts that can regress ordinary TX if offset or SG state is wrong.

## Test/Build Signals
Build signals include successful compilation with XDP, XFRM, PTP, and CN10K paths. Runtime signals include clean NAPI polling under RX/TX load, no CQ operation errors, no DMA debug warnings, correct queue stop/wake behavior, working XDP_PASS/TX/REDIRECT/DROP, accurate TX completions, successful timestamp delivery, and no leaks after interface down or queue cleanup.
