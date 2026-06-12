# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_common.c

## Purpose

`icssg_common.c` provides shared ICSSG Ethernet driver plumbing for DMA channel allocation, NAPI TX/RX polling, SKB/XDP/AF_XDP data paths, timestamp handling, netdev operations, statistics, node parsing, remoteproc core acquisition, resource cleanup, and power management.

## Important APIs/Data Structures

- Exported resource helpers include `prueth_init_tx_chns()`, `prueth_cleanup_tx_chns()`, `prueth_ndev_add_tx_napi()`, `prueth_ndev_del_tx_napi()`, `prueth_init_rx_chns()`, `prueth_cleanup_rx_chns()`, `prueth_prepare_rx_chan()`, `prueth_reset_tx_chan()`, and `prueth_reset_rx_chan()`.
- Exported data-path functions include `icssg_ndo_start_xmit()`, `icssg_napi_rx_poll()`, `prueth_rx_irq()`, `emac_xmit_xdp_frame()`, `prueth_dma_rx_push_mapped()`, cleanup callbacks, and TX completion handling.
- Timestamp APIs include `icssg_ts_to_ns()`, `emac_rx_timestamp()`, `icssg_ndo_set_ts_config()`, `icssg_ndo_get_ts_config()`, and `prueth_cleanup_tx_ts()`.
- The code manipulates `struct prueth`, `struct prueth_emac`, `struct prueth_tx_chn`, `struct prueth_rx_chn`, and `struct prueth_swdata` from `icssg_prueth.h`.
- CPPI5 host descriptors and K3 UDMA glue channels are the core descriptor/ring abstraction.

## Control Flow

- TX channel init creates per-queue UDMA TX channels, descriptor pools, completion IRQs, NAPI instances, hrtimers, and teardown completion state. TX IRQ disables its IRQ and schedules TX NAPI; TX NAPI drains completion descriptors, frees SKB/XDP/XSK resources, updates BQL/stats, wakes queues, handles teardown, and optionally paces IRQ reenable.
- RX channel init creates UDMA RX channels/flows, descriptor pool, page pool, flow IRQs, and records flow IDs. `prueth_prepare_rx_chan()` fills RX rings with page-pool pages or AF_XDP buffers.
- Normal RX NAPI walks flows until budget is exhausted. `emac_rx_packet()` pops a descriptor, validates swdata, syncs page DMA, strips firmware CRC, optionally runs XDP, builds an SKB on pass, applies RX hardware timestamping and switch offload mark, delivers via GRO, and queues a replacement page descriptor.
- AF_XDP zero-copy RX uses `emac_rx_packet_zc()` to pop XSK buffers, run XDP if attached, dispatch SKBs on pass, release or redirect/TX frames, replenish XSK buffers, and manage need-wakeup.
- `icssg_ndo_start_xmit()` maps SKB linear/fragments into CPPI5 descriptors, optionally reserves a TX timestamp cookie, sets firmware destination tags for port/queue/HSR behavior, reports BQL, pushes to TX UDMA, and stops the queue if descriptors are low.
- PM suspend stops running registered netdevs; resume reopens them and reattaches devices.

## Dependencies

- Linux DMA mapping, K3 UDMA glue, CPPI5 descriptor helpers, page_pool, XDP, AF_XDP, NAPI, netdev/BQL, PHY/OF MDIO, remoteproc/pruss, regmap, interrupt, and PM APIs.
- Local ICSSG definitions from `icssg_prueth.h` and descriptor pool helpers from `../k3-cppi-desc-pool.h`.
- Firmware contracts define descriptor EPIB/PSDATA contents, timestamp formats, flow IDs, destination tags, HSR/PRP behavior, and hardware statistics names.

## Integration Points

- Probe/open code in ICSSG-specific files calls these helpers to allocate channels, prepare rings, add NAPI, connect IRQs, start/stop UDMA channels, and expose netdev operations.
- XDP and AF_XDP integrate with page pools, xsk pools, `xdp_do_redirect()`, `xsk_tx_completed()`, and need-wakeup signaling.
- PTP timestamp enablement integrates with firmware TX timestamp cookies and RX PSDATA timestamp fields; statistics integrate with firmware/hardware stat readers.
- Remoteproc helpers acquire PRU/RTU/TX_PRU cores by slice and silicon revision.

## Risks

- This snapshot contains visible duplicated declarations/statements, such as duplicated `struct xdp_frame *xdpf;`, duplicated descriptor count assignment, duplicated swdata assignment, and duplicated RX allocation loop line; these are compile/static-review risks if literal.
- TX timestamp cookie reservation stores SKB references in `tx_ts_skb[]`; all error, timeout, and cleanup paths must release them to avoid leaks.
- Descriptor and buffer ownership is split across SKB, XDP frame, XSK buffer, page pool, CPPI5 descriptors, and UDMA rings; wrong `swdata->type` or cleanup callback use can leak or double-free memory.
- RX strips four CRC bytes unconditionally from firmware packet length; malformed short lengths could underflow if firmware contract is violated.
- IRQ pacing disables IRQs and reenables via NAPI or hrtimer; missed reenables would stall TX/RX.
- HSR/switch-mode destination tags are firmware-sensitive and must match offload feature flags.

## Test/Build Signals

- Build coverage should include ICSSG Ethernet with XDP, AF_XDP, page_pool, K3 UDMA, remoteproc/pruss, and PM configurations.
- Runtime signals include channel allocation/cleanup without descriptor leaks, TX/RX traffic across all queues/flows, BQL queue stop/wake behavior, teardown completion, RX replacement descriptor refill, XDP PASS/TX/DROP/REDIRECT, AF_XDP zero-copy, timestamp enable/disable, and suspend/resume.
- Stress testing should include descriptor exhaustion, memory allocation failure, TX timestamp overflow, IRQ pacing, HSR offload feature combinations, and teardown while traffic is active.
