# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_lib.c

## Purpose

This file implements the shared Wangxun libwx data path and resource-management library. It covers RX packet decoding and buffer recycling, TX descriptor construction and offloads, NAPI polling, interrupt moderation, queue/vector allocation, interrupt capability setup, IRQ freeing, descriptor/ISB DMA resources, netdev statistics, feature negotiation, ring resizing, and service work scheduling.

## important APIs/data structures

- `wx_ptype_lookup` and `wx_decode_ptype` map hardware packet types into `struct wx_dec_ptype` fields used by RX checksum and TX ptype logic.
- RX path data structures include `struct wx_ring`, `struct wx_rx_buffer`, `union wx_rx_desc`, page-pool pages, skb fragments, and per-ring stats.
- TX path data structures include `struct wx_tx_buffer`, `union wx_tx_desc`, `struct wx_tx_context_desc`, descriptor flags, DMA mappings, and netdev queue accounting.
- NAPI and interrupt structures include `struct wx_q_vector`, `struct wx_ring_container`, `struct dim`, MSI-X entries, and ISB DMA memory.
- Exported APIs include `wx_alloc_rx_buffers`, `wx_desc_unused`, `wx_xmit_frame`, NAPI enable/disable, interrupt-scheme setup/clear, `wx_msix_clean_rings`, `wx_free_irq`, ISB helpers, `wx_write_eitr`, `wx_configure_vectors`, ring clean/free/setup helpers, stats and feature hooks, `wx_set_ring`, and service scheduling helpers.

## control flow

- RX NAPI polling runs through `wx_poll`, which cleans TX completions first, then distributes RX budget across rings via `wx_clean_rx_irq`.
- RX cleaning checks descriptor ownership, synchronizes DMA, builds or extends skbs from page-pool pages, handles non-EOP/RSC chains, validates headers, populates hash/checksum/PTP/VLAN/protocol fields, and sends packets to GRO.
- TX submission enters `wx_xmit_frame`, selects a ring from `skb->queue_mapping`, pads tiny packets, prepares VLAN/PTP flags, encodes ptype, emits TSO or checksum context descriptors, optionally invokes ATR, maps skb fragments to DMA descriptors, and rings the hardware tail.
- TX completion unmaps descriptors, accounts bytes/packets, completes netdev queue accounting, wakes stopped subqueues when enough descriptors are free, and schedules PTP worker when a timestamped skb completes.
- Interrupt setup computes queue counts from VMDq/RSS/FDIR limits, acquires MSI-X or falls back to MSI/INTx, allocates q_vectors/rings, maps rings to hardware register indices, and later writes IVAR/EITR programming.
- Resource setup allocates Tx/Rx descriptor rings, software buffer arrays, RX page pools, optional TX head-writeback memory, and interrupt status block DMA memory; cleanup frees these in reverse.
- Feature hooks coordinate RSS enablement, VLAN feature coupling, RSC/LRO state, FDIR perfect/hash modes, tunnel offload restrictions, stats collection, ring resizing, and service timer workqueue scheduling.

## Dependencies

- Linux networking and DMA facilities: NAPI, GRO, page_pool, skb checksum/GSO helpers, VLAN acceleration, netdev queues, DIM interrupt moderation, PCI IRQ vectors, DMA mapping, RCU, workqueues, and timers.
- Internal headers: `wx_type.h`, `wx_lib.h`, `wx_ptp.h`, `wx_hw.h`, and `wx_vf_lib.h`.
- Hardware helpers from `wx_hw.c` provide interrupt enablement, RSS programming, stats updates, ring configuration, and feature side effects.
- PTP integration depends on `wx_ptp_rx_hwtstamp`, `ptp_schedule_worker`, and shared PTP state in `struct wx`.

## integration points

- Netdev transmit operations call `wx_xmit_frame`; NAPI poll is installed by `wx_alloc_q_vector` through `netif_napi_add`.
- Driver open/close paths use `wx_init_interrupt_scheme`, `wx_configure_vectors`, `wx_setup_resources`, `wx_napi_enable_all`, `wx_napi_disable_all`, `wx_free_resources`, and `wx_clear_interrupt_scheme`.
- MSI-X IRQ handlers use `wx_msix_clean_rings` to schedule q_vector NAPI; non-queue IRQ management uses `wx_free_irq` and ISB helpers.
- Ettool and netdev feature operations use `wx_get_stats64`, `wx_set_features`, `wx_fix_features`, `wx_features_check`, and `wx_set_ring`.
- PTP timestamping integrates into both RX descriptor processing and TX completion.

## Risks

- RX page-pool recycling, DMA synchronization, and non-EOP/RSC chaining are sensitive to descriptor ownership and memory barriers.
- TX mapping has complex unwind requirements; any missed unmap or stale `next_to_watch` can leak DMA mappings or falsely report hangs.
- Queue/vector allocation changes affect MSI-X affinity, ring register indices, RSS/VMDq pool mapping, and netdev queue behavior together.
- Feature changes can trigger resets, alter RSC/FDIR/RSS state, or reject tunnel offloads based on header layout and MAC type.
- Ring resizing deliberately allocates replacement resources before freeing old ones; callers must quiesce traffic appropriately before invoking it.

## test/build signals

- Build signal: exported symbols must match `wx_lib.h` and references from PF/VF drivers.
- Runtime signal: interface open/close should allocate/free IRQ vectors, q_vectors, descriptor rings, page pools, and ISB memory without leaks.
- Runtime signal: traffic with checksum offload, TSO/GSO, VLAN tags, tunnels, RSS hash, RX timestamping, and TX timestamping exercises key descriptor paths.
- Runtime signal: `ethtool -K`, ring resizing, MSI-X fallback, and NAPI load tests validate feature and resource transitions.
- Failure signal: DMA mapping errors, page-pool allocation failures, queue stalls, bad checksum flags, or missing IRQ re-enable in NAPI point to data-path regressions.
