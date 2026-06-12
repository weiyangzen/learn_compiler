# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_txrx.c

## Purpose
- Implements the Ionic driver's data path: RX buffer refill and completion handling, TX descriptor posting and cleanup, XDP transmit/redirect, NAPI polling, checksum offload, TSO, doorbell handling, and hardware timestamp traffic.
- Bridges Linux networking SKBs/XDP frames with Ionic queue, completion queue, DMA, page-pool, and interrupt-credit mechanisms.

## Important APIs/Data Structures
- Public entry points include `ionic_start_xmit()`, `ionic_xdp_xmit()`, `ionic_rx_fill()`, `ionic_rx_empty()`, `ionic_tx_empty()`, `ionic_tx_flush()`, `ionic_rx_napi()`, `ionic_tx_napi()`, `ionic_txrx_napi()`, and `ionic_rx_service()`.
- RX helpers manage `struct ionic_rx_desc_info`, `struct ionic_buf_info`, page-pool pages, SG elements, copybreak SKBs, GRO fragments, checksum status, VLAN stripping, RSS hash, and RX hardware timestamps.
- XDP helpers include `ionic_run_xdp()`, `ionic_xdp_post_frame()`, `ionic_xdp_tx_desc_clean()`, and flush/unlink helpers for `XDP_PASS`, `XDP_DROP`, `XDP_TX`, and `XDP_REDIRECT`.
- TX helpers include DMA mapping/unmapping, descriptor composition, SG population, completion servicing, TSO segmentation descriptor posting, and checksum/no-checksum descriptor setup.
- Doorbell helpers `ionic_txq_poke_doorbell()` and `ionic_rxq_poke_doorbell()` implement delayed retry behavior for a doorbell workaround.

## Control Flow
- RX refill computes required buffers from MTU and XDP headroom, allocates or reuses page-pool pages, fills primary and SG descriptors, posts descriptors, and rings the RX doorbell.
- RX completion service checks completion color and queue index, advances queue indices, runs XDP if installed, otherwise builds or copies an SKB, annotates metadata, and passes packets to GRO.
- TX start validates LIF state, redirects timestamp-requested packets to the hardware timestamp queue when configured, chooses a queue from SKB mapping, checks descriptor availability, and posts either TSO or normal TX descriptors.
- TX completion service consumes one CQE and all queue entries through its completion index, unmaps DMA, returns XDP frames or SKBs, updates stats, and wakes netdev queues when space returns.
- NAPI variants service TX-only, RX-only, or combined TX/RX queues, update dynamic interrupt moderation, return interrupt credits, refill RX, flush XDP redirects, and poke doorbells when no work was found.

## Dependencies
- Includes IP, IPv6, VLAN, checksum, netdev queue, XDP, and page-pool kernel APIs.
- Depends on Ionic queue, completion, descriptor, LIF, stats, PHC timestamp, doorbell, and interrupt-credit helpers from `ionic.h`, `ionic_lif.h`, and firmware interface headers.
- Relies on Linux DMA mapping APIs and memory ordering through `dma_wmb()` before TX queue posting.

## Integration Points
- Registered as the netdev transmit path through `ionic_start_xmit()` and as XDP ndo support through `ionic_xdp_xmit()`.
- NAPI poll functions are assigned to Ionic QCQ instances by LIF setup code.
- Per-queue stats consumed by `ionic_stats.c` are updated throughout RX, TX, and XDP paths.
- Timestamp logic integrates with `lif->hwstamp_txq`, `lif->hwstamp_rxq`, and PHC conversion helpers.

## Risks
- Data path correctness depends on exact queue index, completion color, descriptor count, and DMA unmap sequencing.
- XDP multi-fragment handling must keep RX page ownership, DMA sync, and frame return behavior consistent across pass/drop/tx/redirect/error cases.
- TSO descriptor planning must match hardware SG limits; linearization fallback is essential for overly fragmented SKBs.
- Hardware timestamp TX uses a separate queue and drops when unavailable, so timestamp users can see successful netdev completion despite dropped packets.
- Doorbell retry paths use jiffies/deadline logic and queue locks; regressions can stall traffic under the workaround condition.

## Test/Build Signals
- Build signal is successful compilation with current kernel networking APIs and Ionic descriptor definitions.
- Runtime signals include clean TX/RX traffic, `ethtool -S` counter movement, no DMA mapping leaks, no NAPI stalls, and correct behavior with VLAN, checksum, TSO, GRO, and RSS enabled.
- High-value tests include XDP PASS/DROP/TX/REDIRECT, jumbo MTU, fragmented TSO SKBs, RX copybreak threshold changes, hardware timestamp packets, and reset/queue-drain paths.
