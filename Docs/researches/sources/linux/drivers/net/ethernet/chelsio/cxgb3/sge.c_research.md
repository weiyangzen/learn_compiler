# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/sge.c

## Purpose

`sge.c` implements the Chelsio T3 Scatter Gather Engine software datapath. It owns queue-set allocation, Tx descriptor production, Rx response consumption, DMA mapping/unmapping, interrupt dispatch selection, NAPI polling, queue restart logic, and SGE-specific start/stop/timer handling. The file bridges Linux networking primitives (`sk_buff`, `net_device`, NAPI, VLAN/GRO helpers, timers, workqueues) with T3 hardware contexts programmed through register/context helpers.

## Important APIs and data structures

- Public driver entry points include `t3_eth_xmit()`, `t3_offload_tx()`, `t3_mgmt_tx()`, `t3_intr_handler()`, `t3_sge_err_intr_handler()`, `t3_update_qset_coalesce()`, `t3_sge_alloc_qset()`, `t3_start_sge_timers()`, `t3_stop_sge_timers()`, `t3_free_sge_resources()`, `t3_sge_start()`, `t3_sge_stop_dma()`, `t3_sge_stop()`, `t3_sge_init()`, and `t3_sge_prep()`.
- Queue roles are fixed by `enum { TXQ_ETH, TXQ_OFLD, TXQ_CTRL }`; order matters because queue arrays and response credit fields depend on it.
- Hardware descriptor shapes are local: `struct tx_desc`, `struct rx_desc`, and `struct rsp_desc`.
- Software descriptor metadata is held in `struct tx_sw_desc` and `struct rx_sw_desc`. Tx metadata records SKB ownership and SGL positions; Rx metadata records either an SKB or a page chunk plus DMA unmap state.
- `struct deferred_unmap_info` is stored at `skb->head` for offload packets that must remain DMA-mapped until the SKB destructor runs.
- Descriptor sizing uses `flit_desc_map[]`, `sgl_len()`, `flits_to_desc()`, `calc_tx_descs()`, and `calc_tx_descs_ofld()`.
- Queue context identifiers are assigned in `init_qset_cntxt()`, using firmware-exported context and TID ranges for Ethernet, offload, and control queues.

## Control flow

Initialization starts with `t3_sge_prep()`, which sets default queue sizes, coalescing, polling, and max packet parameters, then initializes the SGE register lock. After reset, `t3_sge_init()` programs global SGE registers but does not enable DMA. `t3_sge_alloc_qset()` allocates coherent descriptor rings and software metadata, initializes timers/work items/locks, creates response/free-list/egress contexts through `t3_sge_init_*()` helpers, fills Rx free lists, returns response credits, and arms the response queue holdoff timer. `t3_sge_start()` finally enables DMA through `A_SG_CONTROL`.

Ethernet transmit enters `t3_eth_xmit()`: it validates packet length, selects the queue set from the SKB queue mapping, reclaims completed descriptors, checks ring credits, maps non-immediate payloads, updates producer index/generation state and port stats, optionally orphans the SKB, writes a `CPL_TX_PKT` or `CPL_TX_PKT_LSO` work request via `write_tx_pkt_wr()`, and rings the egress doorbell through `check_ring_tx_db()`.

Offload transmit enters `t3_offload_tx()`, where `skb->priority` selects queue set and control-vs-offload queue. Control packets use `ctrl_xmit()` and must fit as immediate data. Regular offload packets use `ofld_xmit()`, may be queued when descriptors are unavailable, and are resumed by `restart_offloadq()`. Control queue restarts use `restart_ctrlq()`.

Receive and completion processing centers on `process_responses()`. The response loop checks generation bits, consumes descriptors, handles async notifications, immediate data, packet buffers from free list 0 or 1, page-backed Rx buffers, LRO/GRO page aggregation, pure credit responses, Tx completion credits, GTS sleeping indications, response-queue credit returns, and queue restart decisions. Complete Ethernet packets go to `rx_eth()`, which handles CPL stripping, checksum/VLAN metadata, queue recording, GRO or `netif_receive_skb()`, and iSCSI provisioning ARP handling. Complete offload packets go to `rx_offload()` and are bundled for `tdev->recv()`.

Interrupt flow depends on interrupt mode and polling mode. `t3_intr_handler()` selects MSI-X, MSI, or legacy INTx handlers, with separate NAPI and non-NAPI variants. NAPI mode schedules `napi_rx_handler()` for data responses but may process pure responses directly in hard interrupt context through `process_pure_responses()`. Non-NAPI handlers call `process_responses()` directly and write `A_SG_GTS` afterward.

Periodic maintenance is split between `sge_timer_tx()`, which reclaims stale completed Tx descriptors, and `sge_timer_rx()`, which refills free lists and recovers starved response queues. Shutdown paths stop DMA, cancel restart work, delete timers, disable hardware contexts, free buffers, and release rings.

## Dependencies

The file includes Linux networking, DMA, timer, NAPI, VLAN, ARP, IP/TCP, and SKB APIs. It depends on local Chelsio headers `common.h`, `regs.h`, `sge_defs.h`, `t3_cpl.h`, `firmware_exports.h`, and `cxgb3_offload.h`. It calls hardware context helpers implemented in `t3_hw.c` such as `t3_sge_init_ecntxt()`, `t3_sge_init_flcntxt()`, `t3_sge_init_rspcntxt()`, `t3_sge_disable_fl()`, `t3_sge_disable_rspcntxt()`, and `t3_sge_enable_ecntxt()`. It relies on bitfield macros from `sge_defs.h` for response flags, queue credits, generation bits, and context fields, and on CPL layouts/opcodes from `t3_cpl.h`.

## Integration points

- Linux netdev integration occurs through `t3_eth_xmit()` as the Ethernet transmit function and through receive delivery into GRO, `netif_receive_skb()`, or `netif_rx()`.
- Offload integration is via `struct t3cdev`: `t3_offload_tx()` sends offload work requests and `rx_offload()`/`ofld_poll()` deliver received offload SKBs to `adapter->tdev.recv`.
- Hardware integration occurs through MMIO register writes such as `A_SG_KDOORBELL`, `A_SG_GTS`, `A_SG_CONTROL`, and context programming helpers.
- Interrupt integration is exposed by `t3_intr_handler()`, while slow-path SGE errors are handled by `t3_sge_err_intr_handler()` and may schedule doorbell recovery work or call `t3_fatal_err()`.
- Queue allocation integrates adapter parameters (`qset_params`, port count, IRQ vector index, netdev queue) with firmware context IDs and DMA coherent rings.

## Risks

- Descriptor producer/consumer indexes, generation bits, and memory barriers are tightly coupled to hardware ordering. Incorrect ordering around `dma_wmb()`, `dma_rmb()`, `wmb()`, or response generation checks can expose partially written descriptors or stale completions.
- DMA ownership is split across immediate packets, mapped SKBs, page chunks, recycled Rx buffers, and deferred offload unmapping. Mistakes can produce leaks, double-unmaps, stale page references, or device access to freed memory.
- Queue restart logic depends on atomic bit operations and lock ordering between netdev TX locks, queue spinlocks, response queue locks, timers, workqueue tasks, and NAPI. Races may stall queues or ring doorbells at the wrong time.
- Rx memory pressure paths intentionally drop or recycle buffers and alter interrupt holdoff. Subtle regressions can amplify packet drops or prevent free-list recovery.
- The file contains revision- and interrupt-mode-specific paths, especially for MSI-X/MSI/legacy and T3A/T3B behavior. Changes require testing across modes.

## Test and build signals

- Build signals: this file must compile with the rest of the cxgb3 driver and requires the register, CPL, firmware, and common adapter definitions to match its bitfield and structure assumptions.
- Static review should focus on sparse/endian warnings because descriptors store many `__be32` and `__be64` fields and frequently convert between host and device order.
- Runtime signals include successful queue-set allocation, no `CH_ALERT` SGE fatal messages, no Tx ring full errors while queues are awake, no sustained response queue starvation, and stable Tx/Rx counters under traffic.
- Functional coverage should include Ethernet Tx/Rx, checksum offload, VLAN extraction/insertion, TSO, GRO/page-backed Rx, offload send/receive, management control packets, interrupt modes, NAPI/non-NAPI paths, queue stop/restart, and adapter reset/shutdown.
