# Research: sources/linux/drivers/net/ethernet/allwinner/sun4i-emac.c

## Purpose
`sun4i-emac.c` implements the Allwinner A10 EMAC Fast Ethernet platform driver. It manages MMIO registers, optional DMA-engine RX transfers, PHY link updates, IRQ-driven TX/RX, netdev lifecycle, suspend/resume, and device tree probing.

## Important APIs and Data Structures
The root private state is `struct emac_board_info`, which stores clock, device/platform pointers, register base, spinlock, netdev, TX FIFO status, RX completion flag, PHY node and link state, PHY interface, optional RX DMA channel, and physical RX FIFO address.

Optional DMA state is `struct emac_dma_req`, which associates a DMA descriptor, skb, mapped RX buffer address, byte count, and owning device state for completion callbacks.

Netdev integration uses `emac_netdev_ops` for open, stop, start_xmit, timeout, set_rx_mode, PHY ioctl, address validation, MAC setting, and optional poll controller. Ettool integration exposes driver info, message level, and PHY link settings.

## Control Flow
Probe allocates an Ethernet netdev, maps MMIO from DT, maps IRQ, optionally configures an RX DMA channel named `rx`, gets/enables the clock, claims Sunxi SRAM, resolves the PHY phandle, reads or randomizes the MAC address, powers up and resets the device, assigns netdev/ethtool operations, sets carrier down, and registers the netdev.

Open requests the IRQ, resets and initializes the device, connects to the PHY through `of_phy_connect()`, starts the PHY, and starts the netdev queue. Stop stops queue and carrier, stops/disconnects PHY, shuts down EMAC registers, and frees the IRQ.

Transmit flow selects one of two TX FIFO channels, writes the channel selector, copies skb data into the TX IO FIFO using 32-bit writes, records TX bytes, marks the FIFO channel busy, programs the packet length/control register, updates the watchdog timestamp, stops the queue when both FIFOs are occupied, and consumes the skb.

Receive flow loops while RX FIFO byte count is non-zero. It validates an undocumented magic header, flushes/restarts RX on mismatch, parses status/length, records CRC/length errors, allocates an skb for good packets, and either schedules a DMA transfer for large packets when `rx_chan` exists or reads data from the RX IO FIFO directly. Completed packets are passed to `netif_rx()`.

Interrupt flow disables all EMAC interrupts, reads and clears interrupt status, calls RX processing when RX complete and no DMA callback is outstanding, handles TX completion/abort, and reenables RX interrupts only when RX processing is complete. DMA completion unmaps the RX buffer, submits the skb, disables RX DMA mode, reenables RX interrupt, and marks RX complete.

## Dependencies
The driver depends on platform device/OF, MMIO, IRQ mapping, clocks, phylib/of_mdio, ethtool, netdevice, MII helpers, Sunxi SRAM claiming, and optional DMA-engine slave transfers.

## Integration Points
Device tree compatible strings are `allwinner,sun4i-a10-emac` and deprecated `allwinner,sun4i-emac`. The driver expects a PHY phandle under `phy-handle` or `phy`, a clock, SRAM ownership through the Sunxi SRAM API, and optionally an RX DMA channel named `rx`. Kconfig selects PHY/MDIO support.

## Risks
The driver uses spinlock-protected register accesses and disables interrupts while doing potentially long RX loops. Optional DMA RX breaks out of the RX loop until callback completion, making `emacrx_completed_flag` central to interrupt masking correctness. TX copies only linear skb data into a FIFO and has a two-slot FIFO status model. The RX path depends on an undocumented magic value and manual FIFO flush recovery. Probe error paths release `db->rx_chan` even when it can be NULL, so cleanup assumes DMA helpers tolerate that state.

## Test and Build Signals
Build signals include successful `CONFIG_SUN4I_EMAC` compilation with Sunxi/OF/PHY dependencies. Runtime signals include DT probe, clock enable, SRAM claim, valid or randomized MAC, PHY attach and link status prints, IRQ-driven TX completion, RX packets through direct FIFO and optionally DMA path, suspend/resume register reinitialization, and clean remove releasing DMA, SRAM, clock, IRQ mapping, and MMIO.
