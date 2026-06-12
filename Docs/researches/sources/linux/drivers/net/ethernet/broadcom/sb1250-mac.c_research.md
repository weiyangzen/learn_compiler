# Research: sources/linux/drivers/net/ethernet/broadcom/sb1250-mac.c

## Purpose

`sb1250-mac.c` is the Linux Ethernet driver for Broadcom/SiByte SB1250-family SoC MACs. It implements platform probing, net_device operations, a bit-banged MDIO bus, PHY attachment, DMA descriptor ring management, interrupt/NAPI receive processing, transmit queueing and reclaim, multicast/promiscuous filtering, and MAC speed/duplex/flow-control programming.

## Important APIs/data structures

- Module parameters `debug`, `int_pktcnt_tx`, `int_timeout_tx`, `int_pktcnt_rx`, and `int_timeout_rx` control logging and optional interrupt coalescing.
- `struct sbdmadscr` is the two-word hardware DMA descriptor.
- `struct sbmacdma` tracks one DMA channel's hardware register pointers, descriptor table, context table, physical address, add/remove pointers, direction, and coalescing settings.
- `struct sbmac_softc` is the private device state, including netdev, NAPI, PHY, MDIO bus, lock, register pointers, MAC state, link settings, hardware address, TX/RX DMA channels, checksum flag, and device index.
- `sbmac_netdev_ops` provides open, close, transmit, RX mode, timeout, PHY ioctl, address validation/change, and optional netpoll callbacks.
- `sbmac_mii_read()` and `sbmac_mii_write()` implement MDIO transactions by manually toggling MDIO/MDC bits in the MAC MDIO register.
- `sbmac_probe()` and `sbmac_remove()` bind/unbind the platform driver.

## Control flow

- Probe obtains and maps the MMIO resource, checks whether firmware left a nonzero hardware address in `R_MAC_ETHERNET_ADDR`, allocates an Ethernet device, stores the MMIO base, and calls `sbmac_init()`.
- Initialization reads and clears the firmware-programmed MAC address, initializes descriptor contexts and register pointers, sets netdev ops and NAPI, assigns the platform IRQ, configures RX checksum offset support, allocates/registers the MDIO bus, registers the netdev, and logs the device.
- Open clears pending status, requests the shared IRQ, resets link settings, attaches to the first PHY on the MDIO bus, starts the MAC channel, starts the TX queue, applies RX mode, starts the PHY, and enables NAPI.
- `sbmac_channel_start()` programs MAC config/FIFO/frame/filter tables, starts RX/TX DMA channels, sets speed/duplex/flow control, fills the RX ring, enables MAC/DMA, enables interrupts, enables unicast/broadcast receive, restores multicast/promiscuous state, and marks the channel on.
- TX starts in `sbmac_start_tx()`, which locks, adds the skb to the TX descriptor ring, stops the queue on ring full, and lets hardware transmit after writing the descriptor count register.
- RX interrupts schedule NAPI. `sbmac_poll()` calls `sbdma_rx_process()` for RX work and `sbdma_tx_process()` for TX reclaim, then reenables interrupts when the budget is not exhausted.
- RX processing compares the software remove pointer with the hardware current descriptor, replaces each completed receive buffer before delivering the old skb, handles checksum-offload flags, updates stats, and passes packets through `netif_receive_skb()` in poll mode or `netif_rx()` outside polling.
- Close disables NAPI, stops PHY, stops the channel, stops the TX queue, disconnects PHY, releases IRQ, and empties TX/RX rings.
- Remove unregisters the netdev, frees descriptor contexts, unregisters/frees MDIO bus, unmaps MMIO, and frees the netdev.

## Dependencies

- SiByte/SB1250 architecture register definitions and SoC variables/macros for MAC, DMA, MDIO, interrupt numbers, FIFO thresholds, and SoC revision handling.
- Linux netdev, NAPI, PHYLIB, MII bus, platform driver, interrupt, skb, and Ethernet address helpers.
- Raw 64-bit MMIO accessors (`__raw_readq()`/`__raw_writeq()`) are used throughout for MAC/DMA registers.
- `virt_to_phys()` is used for descriptor tables and skb data rather than the streaming DMA API, reflecting platform-specific DMA assumptions.

## Integration points

- The platform driver name is `sb1250-mac`; platform resources provide each MAC's MMIO region and platform ID.
- Firmware communicates whether a MAC should be used, and its address, through `R_MAC_ETHERNET_ADDR`.
- The driver registers a private MDIO bus named `sb1250-mac-mdio` and attaches the netdev to the first discovered PHY using `PHY_INTERFACE_MODE_GMII`.
- PHY link changes call `sbmac_mii_poll()`, which restarts the channel when speed, duplex, or flow control changes.
- Netpoll can call the IRQ handler manually when `CONFIG_NET_POLL_CONTROLLER` is enabled.

## Risks

- The driver uses `virt_to_phys()` for skb data and descriptor memory, with comments relying on cacheline alignment and platform DMA behavior. This is fragile outside the intended SiByte memory model.
- RX replacement allocates a new skb before delivering the old one; allocation failure requeues the old buffer and drops current work, which can affect forward progress under memory pressure.
- TX ring full handling returns `NETDEV_TX_BUSY` without queuing a fallback skb; callers must retry through the stopped queue.
- Channel restarts on PHY changes stop/start DMA and refill rings while protected by the driver lock; races with IRQ/NAPI/TX paths would be high-impact.
- Multicast programming only uses perfect filters and silently stops adding entries when the table fills, except `IFF_ALLMULTI` mode.
- Probe stores different pointer types in platform driver data during initialization (`dev` before `sbmac_init()`, then `mii_bus` inside `sbmac_init()`), while remove expects a netdev; this apparent inconsistency is a notable integration risk to verify against surrounding platform conventions.

## Test/build signals

- Build under the relevant SiByte configurations (`CONFIG_SIBYTE_SB1250`, `CONFIG_SIBYTE_BCM112X`, or `CONFIG_SIBYTE_BCM1x80`) with PHYLIB, MII bus, NAPI, and optional `CONFIG_SBMAC_COALESCE`/netpoll.
- Probe smoke tests should verify firmware-provided MAC address detection, MMIO mapping, MDIO registration, PHY discovery, and netdev registration.
- Runtime tests should exercise up/down cycles, PHY link speed/duplex changes, RX/TX traffic, RX checksum offload, multicast/promiscuous modes, TX timeout handling, NAPI budget exhaustion, interrupt coalescing settings, and remove/unload cleanup.
- Stress tests should target low-memory RX allocation failure, TX ring exhaustion, repeated PHY renegotiation while traffic flows, and descriptor ring wraparound.
