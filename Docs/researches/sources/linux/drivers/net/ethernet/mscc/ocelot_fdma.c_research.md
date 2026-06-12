# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_fdma.c

## Purpose

This file implements the FDMA packet path for Ocelot: DMA-based extraction from the switch to Linux RX and injection from Linux TX into the switch. It replaces the slower register FIFO injection/extraction path when the FDMA block is present and successfully initialized.

## Important APIs/Data Structures

- `DEFINE_STATIC_KEY_FALSE(ocelot_fdma_enabled)` gates the netdev TX path.
- TX/RX rings use `struct ocelot_fdma_dcb` descriptors and the ring metadata from `ocelot_fdma.h`.
- FDMA register access is local through `ocelot_fdma_readl()` and `ocelot_fdma_writel()` against `ocelot->targets[FDMA]`.
- Public entry points are `ocelot_fdma_init()`, `ocelot_fdma_start()`, `ocelot_fdma_deinit()`, `ocelot_fdma_inject_frame()`, `ocelot_fdma_netdev_init()`, and `ocelot_fdma_netdev_deinit()`.

## Control Flow

Initialization allocates an `ocelot_fdma` context, requests the named `fdma` IRQ, allocates coherent DCB memory, splits it into TX and RX descriptor rings, fills RX descriptors with page-backed buffers, and enables the static key. `ocelot_fdma_start()` configures QS injection/extraction group 0 for DMA mode, enables LLP/frame interrupts, enables NAPI, and activates the RX channel.

TX begins in `ocelot_fdma_inject_frame()`, which locks the TX ring, stops the netdev queue if the ring is full, expands/linearizes the SKB for IFH and FCS space, prepends the Ocelot IFH, maps the SKB, and chains or directly activates a TX DCB. TX completion is handled from NAPI by scanning processed DCBs, unmapping SKBs, consuming them, waking stopped queues, and restarting the injection channel if it stopped at a NULL LLP.

RX work is scheduled by `ocelot_fdma_interrupt()`. NAPI disables interrupts, checks whether RX stopped, collects DCBs with nonzero block length, builds or extends SKBs from recycled page halves, strips the Ocelot tag and FCS, maps the source port to a netdev, applies PTP RX timestamps, and feeds the packet into the stack. Freed RX slots are refilled and the RX channel is restarted when needed.

## Dependencies

The file depends on Linux DMA mapping, NAPI, SKB/page APIs, platform IRQs, `ocelot_qs.h`, IFH helpers, PTP RX timestamp helpers, `ocelot_port_to_netdev()`, and FDMA register definitions from `ocelot_fdma.h`.

## Integration Points

`ocelot_net.c` selects FDMA TX using the static branch and initializes NAPI on the first probed netdev. The RX path delivers packets to the Ocelot port netdevs. The PTP layer supplies RX timestamp conversion from the extracted frame header.

## Risks

Descriptor ring logic is sensitive to NULL LLP placement and channel restart ordering. Page recycling depends on reference counts and DMA sync direction being correct. `ocelot_fdma_send_skb()` contains an unreachable duplicate `return` after DMA-map failure; harmless but a source-quality warning. `ocelot_fdma_rings_alloc()` calls `ocelot_fdma_alloc_rx_buffs()` with the TX ring free count, which currently yields a large initial count but is a surprising dependency between rings.

## Test/Build Signals

Build signals include successful compilation with FDMA and QS register definitions. Runtime signals include IRQ registration, NAPI being enabled, RX traffic arriving on the correct port, TX queue wake/stop behavior under load, no DMA mapping warnings, no "Unable to stop RX channel" or FDMA error logs, and correct PTP timestamp delivery when enabled.
