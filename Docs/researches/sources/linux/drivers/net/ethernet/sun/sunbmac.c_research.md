# Research: sources/linux/drivers/net/ethernet/sun/sunbmac.c

## Purpose

`sunbmac.c` implements the Sun BigMAC 100baseT Ethernet netdevice driver for SPARC/SBUS systems. It probes a BigMAC child under a QEC parent, maps QEC/BigMAC/transceiver register windows, allocates DMA descriptor rings, initializes hardware, handles interrupt-driven RX/TX, performs simple PHY link probing through a bit-banged transceiver interface, and exposes netdevice and ethtool operations.

## Important APIs and Data Structures

- Module metadata identifies the driver as `sunbmac`, version `2.1`, with GPL licensing.
- `qec_global_reset()` and `qec_init()` control the shared QEC block: reset, burst size selection, BigMAC mode, packet size, and local-memory TX/RX partitioning.
- `bigmac_tx_reset()`, `bigmac_rx_reset()`, and `bigmac_stop()` disable/reset the MAC transmitter and receiver.
- `bigmac_get_counters()` transfers hardware counter registers into `net_device_stats`.
- `bigmac_init_rings()` and `bigmac_clean_rings()` own RX/TX skb arrays and hardware descriptors in `struct bmac_init_block`.
- The transceiver helpers (`idle_transceiver()`, `write_tcvr_bit()`, `read_tcvr_bit()`, `bigmac_tcvr_read()`, `bigmac_tcvr_write()`, `bigmac_tcvr_init()`) implement low-level MII management over PAL registers.
- Link management uses PHY register shadows `sw_bmsr` and `sw_bmcr`, `bigmac_begin_auto_negotiation()`, `try_next_permutation()`, and `bigmac_timer()`. It forces 100baseT first, then 10baseT if link does not come up.
- `bigmac_init_hw()` is the central hardware bring-up routine.
- `bigmac_interrupt()` dispatches error recovery, TX completions, and RX completions from QEC/channel status bits.
- `bigmac_start_xmit()`, `bigmac_tx()`, and `bigmac_rx()` implement the data path.
- `bigmac_set_multicast()` programs promiscuous/all-multicast/hash-filter modes.
- `bigmac_ether_init()`, `bigmac_sbus_probe()`, `bigmac_sbus_remove()`, and `bigmac_sbus_driver` implement platform-driver attachment and teardown.

## Control Flow

Probe flow:

1. `bigmac_sbus_probe()` receives a BigMAC platform device and derives its QEC parent.
2. `bigmac_ether_init()` allocates an Ethernet netdevice with `struct bigmac` private data and seeds the MAC address from `idprom`.
3. It maps QEC global registers, verifies BigMAC mode, resets QEC, reads burst-size properties, initializes QEC, maps channel/core/transceiver registers, stops the MAC, allocates the coherent descriptor block, initializes timer state, installs netdev/ethtool ops, assigns IRQ, registers the netdevice, and stores driver data.

Open/init flow:

1. `bigmac_open()` requests the shared IRQ, initializes the timer, and calls `bigmac_init_hw()`.
2. `bigmac_init_hw()` snapshots counters, resets and initializes QEC, initializes rings, detects/configures the transceiver, stops TX/RX, writes MAC address registers, clears multicast hash tables, configures RX/TX defaults, writes descriptor DMA base addresses, sets FIFO pointers and interrupt masks, enables TX/RX, then starts the link timer process.
3. `bigmac_begin_auto_negotiation()` resets the PHY, forces 100baseT, and schedules `bigmac_timer()` to check link state and fall back to 10baseT if needed.

Transmit flow:

1. `bigmac_start_xmit()` DMA-maps the skb data, takes `bp->lock`, writes a TX descriptor with `TXD_UPDATE`, stores the skb, fills address and ownership/SOP/EOP/length flags, advances `tx_new`, possibly stops the queue, releases the lock, and writes `CREG_CTRL_TWAKEUP`.
2. `bigmac_interrupt()` calls `bigmac_tx()` on `CREG_STAT_TXIRQ`.
3. `bigmac_tx()` walks from `tx_old` to `tx_new` until it sees a descriptor still owned by hardware, unmaps DMA, updates stats, frees skbs, advances `tx_old`, and wakes the queue if space returned.

Receive flow:

1. `bigmac_init_rings()` allocates aligned RX skbs, reserves offset bytes, maps them for DMA, and gives descriptors to hardware with `RXD_OWN`.
2. `bigmac_interrupt()` calls `bigmac_rx()` on `CREG_STAT_RXIRQ`.
3. `bigmac_rx()` consumes descriptors where ownership returned to software, drops too-short packets, either swaps in a new large-buffer skb or copies small packets into a fresh skb, returns/reposts the descriptor, calls `eth_type_trans()` and `netif_rx()`, and updates RX stats.

Error and shutdown flow:

1. `bigmac_interrupt()` detects QEC or channel error bits and calls `bigmac_is_medium_rare()`, which logs specific errors and reinitializes hardware.
2. `bigmac_tx_timeout()` also reinitializes hardware and wakes the TX queue.
3. `bigmac_close()` deletes the timer, marks it asleep, stops MAC TX/RX, cleans rings, and frees the IRQ.
4. `bigmac_sbus_remove()` unregisters the netdevice, unmaps register resources, frees coherent descriptors, and frees the netdevice.

## Dependencies

The file depends on Linux netdevice, Ethernet, skb, ethtool, MII, interrupt, DMA mapping, platform device, Open Firmware, delay, CRC, and module APIs. It also depends on SPARC/SBUS-specific facilities such as `sbus_readl()`, `sbus_writel()`, `of_ioremap()`, `of_iounmap()`, `idprom`, Open Firmware properties, SBUS burst constants, and device IRQ/resource layout.

Its internal hardware definitions come from `sunbmac.h`.

## Integration Points

- Netdevice operations: open, stop, start_xmit, get_stats, set_rx_mode, tx_timeout, set_mac_address, and validate_addr.
- Ethtool operations: driver info and link state probing through the transceiver MII read path.
- Platform-driver integration: Open Firmware match name `"be"` and `module_platform_driver()`.
- QEC parent integration: the BigMAC child depends on the parent device resources for global registers and local-memory sizing.
- DMA integration: coherent descriptor allocation plus streaming `dma_map_single()`, `dma_unmap_single()`, and sync calls for RX copies.
- IRQ integration: one shared IRQ handles errors, TX completion, and RX completion without NAPI.

## Risks

- `qec_global_reset()` returns `-1` on failure but `bigmac_init_hw()` does not check that return during normal reinitialization.
- RX ring initialization can leave entries without skbs if allocation fails; later RX reset/reuse logic must tolerate holes carefully.
- DMA mapping return values are not checked for mapping errors in TX or RX setup.
- Error recovery calls `bigmac_init_hw()` from interrupt context with `non_blocking=true`; all allocations and waits in that path must remain IRQ-safe enough for this old driver design.
- Link management is not full IEEE autonegotiation. It resets the PHY and tries forced 100baseT then 10baseT, so duplex negotiation and modern PHY behavior are limited.
- The interrupt handler always returns `IRQ_HANDLED`, even if status did not belong to this device.
- The RX path uses `netif_rx()` rather than NAPI, which can be less resilient under high packet rates.
- Register programming and descriptor ownership depend on implicit ordering through SBUS accessors and descriptor writes; careless changes can race hardware.

## Test and Build Signals

- Build signals: successful compilation as a platform/SBUS network driver with `sunbmac.h` and SPARC-specific headers available.
- Probe signal: driver logs its version once, maps all resources, registers a netdevice, and prints the BigMAC Ethernet address.
- Open signal: IRQ request succeeds, QEC reset/init completes, descriptor rings are initialized, TX/RX are enabled, and the link timer starts.
- Link signal: timer logs either link up at 100baseT/10baseT or link-down/cable warnings after retries.
- Traffic signal: TX descriptors are reclaimed, RX packets reach `netif_rx()`, stats counters advance, and queues stop/wake around ring fullness.
- Recovery signal: induced QEC/BigMAC errors or TX timeout cause hardware reinitialization without leaking skbs or wedging the queue.
