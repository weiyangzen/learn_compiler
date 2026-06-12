# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_fdma.c

## Purpose
This file implements LAN966x frame DMA datapath support for CPU extraction/injection, including RX page-pool allocation, TX descriptor management, NAPI polling, XDP integration, FDMA interrupts, and MTU-driven RX pool reloads.

## Important APIs/Data Structures
`struct lan966x_rx` owns RX FDMA descriptors, page-pool, page pointers, page order, and max frame size. `struct lan966x_tx` owns TX descriptors and `struct lan966x_tx_dcb_buf` metadata for SKB, XDP frame, or page-backed transmissions. Exported APIs include `lan966x_fdma_init`, `lan966x_fdma_deinit`, `lan966x_fdma_xmit`, `lan966x_fdma_xmit_xdpf`, `lan966x_fdma_change_mtu`, `lan966x_fdma_reload_page_pool`, netdev NAPI attach/detach, and the IRQ handler.

## Control Flow
Initialization configures RX and TX FDMA channels, allocates coherent descriptor rings, creates a page-pool, and starts RX. FDMA IRQ disables DB interrupts, acknowledges them, and schedules NAPI. NAPI reclaims completed TX buffers, processes RX frames, runs XDP when attached, builds SKBs for pass-through frames, reloads consumed RX descriptors, flushes XDP redirects, and reenables interrupts on completion. TX finds a free descriptor, maps SKB or XDP memory, prepends IFH as needed, marks metadata, and activates or reloads the TX channel. MTU changes disable CPU traffic, quiesce NAPI, rebuild RX descriptors/page-pool, and restore or roll back.

## Dependencies
It depends on FDMA shared APIs, page_pool helpers, DMA mapping, NAPI, XDP helpers, IFH helpers from `lan966x_main.c`, PTP RX/TX timestamp hooks, and LAN966x register access macros.

## Integration Points
`lan966x_main.c` selects FDMA mode when an FDMA IRQ is present and calls FDMA TX from `ndo_start_xmit`. XDP port setup registers RX queues against this file's page-pool. PTP, bridge offload marking, and per-netdev stats are updated inside RX/TX paths.

## Risks
Descriptor ownership and page-pool lifetime are delicate during MTU reload and teardown. TX cleanup must release SKBs, XDP frames, or recycled pages according to metadata flags. RX uses IFH source-port extraction and treats invalid ports as fatal for the current frame. DMA direction changes when XDP is present, so page-pool reload is needed when XDP state changes.

## Test/Build Signals
Runtime signals include successful FDMA IRQ request, NAPI attachment to the first FDMA netdev, packet RX/TX under load, XDP pass/drop/tx/redirect paths, MTU change recovery, no DMA mapping warnings, and no leaked page-pool pages on remove.
