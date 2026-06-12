# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/sge.c

## Purpose
This file implements the Chelsio cxgb4 Scatter Gather Engine data path. It owns Ethernet, VF Ethernet, offload, crypto, ETHOFLD, control, RX response, interrupt, timer, queue allocation, queue teardown, and soft SGE initialization logic. Its main job is to translate Linux `sk_buff` traffic and firmware/CPL events into Chelsio SGE work requests, DMA rings, free lists, and NAPI-delivered packets.

## Important APIs/Data Structures
- Exported transmit and DMA helpers: `cxgb4_map_skb`, `cxgb4_reclaim_completed_tx`, `cxgb4_write_sgl`, `cxgb4_write_partial_sgl`, `cxgb4_ring_tx_db`, `cxgb4_inline_tx_skb`, `t4_start_xmit`, `cxgb4_ofld_send`, `cxgb4_immdata_send`, and `cxgb4_crypto_send`.
- RX delivery helpers: `cxgb4_pktgl_to_skb`, `t4_ethrx_handler`, `cxgb4_ethofld_rx_handler`, and the internal `process_responses` NAPI path.
- Queue allocation/free APIs: `t4_sge_alloc_rxq`, `t4_sge_alloc_eth_txq`, `t4_sge_alloc_ctrl_txq`, `t4_sge_mod_ctrl_txq`, `t4_sge_alloc_uld_txq`, `t4_sge_alloc_ethofld_txq`, `free_rspq_fl`, `free_txq`, `t4_sge_free_ethofld_txq`, and `t4_free_sge_resources`.
- Lifecycle APIs: `t4_sge_init`, `t4_sge_start`, `t4_sge_stop`, and `t4_intr_handler`.
- Core data structures are defined outside this file but used throughout: `struct adapter`, `struct sge`, `struct sge_txq`, `struct sge_eth_txq`, `struct sge_rspq`, `struct sge_fl`, `struct sge_eth_rxq`, `struct sge_ctrl_txq`, `struct sge_uld_txq`, `struct sge_eohw_txq`, and `struct sge_eosw_txq`.
- Local `struct rx_sw_desc` tracks one RX free-list buffer page and DMA address. Low bits of `dma_addr` encode SGE buffer-size indices plus the software-only `RX_UNMAPPED_BUF` state.

## Control Flow
TX starts at `t4_start_xmit()`, which chooses VF transmit, ETHOFLD transmit, PTP-protected transmit, or normal Ethernet transmit. `cxgb4_eth_xmit()` validates packet length, handles IPsec/TLS offload redirection, selects the TX queue, reclaims completed descriptors, computes WR flits/descriptors, maps non-immediate SKBs, fills firmware/CPL headers for normal, TSO, USO, tunnel LSO, PTP, VLAN, checksum, and FCoE cases, advances software producer state, and rings the TX doorbell. `cxgb4_vf_eth_xmit()` follows the same pattern with the VF-specific `FW_ETH_TX_PKT_VM_WR` format.

Control and ULD TX use different queuing. `ctrl_xmit()` only accepts immediate WRs, lazily reclaims descriptors, queues packets while full, and `restart_ctrlq()` drains that queue after an egress update. Offload packets go through `ofld_xmit()` into `service_ofldq()`, which serializes pending SKBs onto a hardware queue, maps payloads when needed, and stops on full rings or DMA-map failures. `cxgb4_immdata_send()` provides a direct immediate WR path when the offload queue is uncontended. ETHOFLD uses a software queue plus a hardware offload queue; FLOWC state transitions are driven by `cxgb4_ethofld_send_flowc()`, `ethofld_xmit()`, `ethofld_hard_xmit()`, `cxgb4_ethofld_rx_handler()`, and `cxgb4_ethofld_restart()`.

RX processing is driven by interrupt handlers scheduling NAPI. `process_responses()` checks generation bits, distinguishes free-list packet buffers, CPL-only responses, and asynchronous messages, builds `struct pkt_gl` gather lists from free-list descriptors, calls the response queue handler, advances response indices, and refills free lists. `t4_ethrx_handler()` handles TX completion messages, trace packets, loopback self-test packets, GRO, SKB construction, PTP RX/TX timestamp paths, checksum status, VLAN tags, RX hash, NAPI ID, and `netif_receive_skb()`.

Timers provide recovery and maintenance. `sge_rx_timer_cb()` revisits starving free lists and runs IDMA monitoring for the master PF. `sge_tx_timer_cb()` restarts queues stopped by DMA mapping errors, reclaims PTP and Ethernet TX completions, and shortens its period when it exhausts the reclaim budget.

## Dependencies
- Linux networking, DMA, NAPI, SKB, GRO, VLAN, TCP/IP, IPv6, XFRM, busy-poll, timer, tasklet, spinlock, and completion infrastructure.
- Chelsio driver-local headers: `cxgb4.h`, `t4_regs.h`, `t4_values.h`, `t4_msg.h`, `t4fw_api.h`, `cxgb4_ptp.h`, `cxgb4_uld.h`, `cxgb4_tc_mqprio.h`, and `sched.h`.
- Firmware mailbox commands such as `FW_IQ_CMD`, `FW_EQ_ETH_CMD`, `FW_EQ_CTRL_CMD`, `FW_EQ_OFLD_CMD`, `FW_FLOWC_WR`, and CPL messages such as RX packet, SGE egress update, FW4 ACK, FW4 message, trace packet, and PTP MPS packet forms.
- Chip-version helpers from `t4_chip_type.h` influence doorbell fields, host buffer sizes, LSO format, congestion thresholds, and fetch burst sizes.

## Integration Points
- The netdev transmit hook ultimately calls `t4_start_xmit()`, while upper-layer drivers call exported offload/crypto/immediate send helpers.
- `t4_mgmt_tx()` is the management/control WR path used by other cxgb4 modules, including SMT writes.
- Queue allocation routines are called during adapter bring-up; free routines are used during teardown and error unwinding.
- `t4_intr_handler()` selects the IRQ entry point used by PCI setup code based on MSI-X, MSI, or INTx mode.
- RX handlers integrate with firmware event queues, Ethernet queues, ETHOFLD completion queues, PTP timestamping, ethtool loopback testing, traffic-class mqprio ETHOFLD state, and adapter reverse queue maps.

## Risks
- Ring wrap handling is subtle for inline data and SGLs; mistakes in `end`, `stat`, and descriptor-boundary logic can corrupt adjacent descriptors.
- DMA ownership is split across immediate, mapped, deferred-unmap, PTP, offload, and ETHOFLD paths. Missed unmap, double unmap, or wrong `skb_orphan()` timing can produce leaks or use-after-free behavior.
- Queue full handling depends on correct firmware egress-update requests. Incorrect stop thresholds or completion routing can leave netdev, control, offload, or ETHOFLD queues stalled.
- RX free-list accounting relies on `q->offset`, low-bit-encoded DMA addresses, and packed-buffer alignment. Incorrect restore/refill behavior can lose buffers or expose unmapped pages to hardware.
- Many code paths branch on T4/T5/T6 capabilities. A chip-version mismatch can select the wrong doorbell encoding, fetch burst size, checksum header field, LSO layout, or congestion threshold.
- `BUG_ON()` and `WARN_ON()` remain in several data-path assumptions, so malformed state can escalate from packet loss to kernel warnings or crashes.

## Test/Build Signals
- Build coverage requires the full cxgb4 driver context because most structures and firmware constants live in other headers.
- Runtime signals include TX queue stop/restart counters, mapping error counters, RX drop/bad packet counters, VLAN/checksum/GRO counters, starving free-list counters, and device error logs.
- `cxgb4_selftest_lb_pkt()` provides an ethtool loopback self-test path that injects `CHELSIO_SELFTEST` and waits for completion.
- Interrupt/NAPI behavior can be validated by MSI-X, MSI, and INTx configurations, plus timer-driven recovery for RX starvation and TX mapping failures.
