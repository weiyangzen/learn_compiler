# Research: sources/linux/drivers/net/ethernet/amd/au1000_eth.c

## Purpose

This file implements the Alchemy Au1x00 on-chip Ethernet MAC driver. It handles platform-device probing/removal, MAC and MACDMA MMIO mapping, coherent data-buffer allocation, MDIO bus registration, PHY discovery/attachment, link adjustment, hardware register-ring setup, RX/TX data paths, interrupt handling, multicast filtering, ethtool support, timeout recovery, and module registration.

## Important APIs/Data Structures

- `struct au1000_private` from `au1000_eth.h` stores buffer descriptors, hardware RX/TX register-ring pointers, active buffer ownership, head/tail indexes, MAC identity, PHY configuration, MII bus, MMIO pointers, coherent buffer pool, lock, and message level.
- `struct mac_reg`, `struct rx_dma`, and `struct tx_dma` model the memory-mapped MAC control and DMA descriptor registers.
- `struct db_dest` tracks software-managed coherent buffers with virtual and DMA addresses.
- `au1000_netdev_ops` provides open, close, transmit, receive-mode, PHY ioctl, timeout, MAC set, and MAC validation callbacks.
- `au1000_ethtool_ops` exposes driver info, link status, message level, and PHY link settings.
- Register/bit macros in this file define MAC control, MDIO, flow control, enable/reset, TX status, and RX status behavior.

## Control Flow

- `au1000_probe()` obtains platform resources for MAC registers, MAC enable, IRQ, and MACDMA registers; reserves regions; allocates the netdev; allocates coherent RX/TX buffers; maps MMIO; sets up hardware ring pointers; reads platform data for MAC/PHY configuration; registers an MDIO bus; probes and attaches a PHY when present; initializes buffer descriptors and DMA registers; resets the MAC; registers the netdev; and logs the device.
- `au1000_open()` requests the IRQ, initializes hardware via `au1000_init()`, starts the PHY if attached, and starts the queue.
- `au1000_init()` enables/resets the MAC, writes the MAC address, enables all RX DMA buffers, configures endian and duplex behavior, enables RX/TX, and sets VLAN tag support.
- `au1000_tx()` checks the current TX hardware descriptor, handles completed status, copies skb data into the coherent TX buffer, pads short packets, updates stats, writes the DMA address and enable bit, frees the skb, advances `tx_head`, and stops the queue only when hardware is still busy.
- `au1000_interrupt()` calls `au1000_rx()` first and then `au1000_tx_ack()` to acknowledge completed TX descriptors.
- `au1000_rx()` loops over RX descriptors with `RX_T_DONE`, updates stats, allocates an skb for good frames, copies data out of the coherent buffer, submits packets with `netif_rx()`, and re-enables the RX buffer.
- `au1000_adjust_link()` is the PHY callback; it reacts to speed, duplex, and link changes, stopping RX/TX before duplex reconfiguration and logging link transitions.
- `au1000_remove()` unregisters the netdev, unregisters/frees MDIO bus state, releases buffers, unmaps MMIO, releases memory regions, and frees the netdev.

## Dependencies

- Linux platform-device, netdevice, PHY/MDIO, ethtool, DMA mapping, interrupt, IO, skbuff, CRC, and module APIs.
- MIPS/Au1x00 platform headers (`au1000.h`, `au1xxx_eth.h`, `prom.h`) for platform data and hardware definitions.
- `au1000_eth.h` supplies software structures, ring counts, buffer sizes, and timeouts.

## Integration Points

- Platform integration uses `module_platform_driver()` with driver name `au1000-eth`.
- PHY integration uses an `mii_bus` with custom MDIO read/write/reset callbacks, `phy_connect()`, `phy_start()`, `phy_stop()`, and phylib ethtool helpers.
- The network stack integrates through `net_device_ops`, `phy_do_ioctl_running`, and ethtool operations.
- Board-specific PHY search behavior is controlled by `struct au1000_eth_platform_data` when provided.

## Risks

- `au1000_mii_probe()` has a suspicious `phy1_search_mac0` loop that breaks immediately when `aup->mac_id == 1`, undermining the intended fallback search on MAC0.
- `au1000_close()` calls `free_irq()` while holding `aup->lock`; freeing IRQs under a spinlock can be risky if teardown waits for handlers that also use the lock.
- Buffer-descriptor freelist manipulation is simple and assumes single-threaded setup/teardown use; the data path depends on fixed one-buffer-per-hardware-descriptor ownership.
- TX completion stats are partially updated on enqueue (`tx_packets`, `tx_bytes`) and partially on ack for errors; this can skew stats after failed transmissions.
- MMIO register "rings" are hardware registers, not memory descriptors, so pointer setup must match the exact MACDMA layout.

## Test/Build Signals

- Build signal: platform/MIPS configuration must provide Au1x00 headers, platform data type definitions, and PHY APIs.
- Probe signal: successful probe logs "Au1xx0 Ethernet found" with base and IRQ, and PHY attachment logs link information.
- Runtime signal: RX/TX stats, link up/down messages, ethtool link settings, and MDIO reads/writes validate core integration.
- Recovery signal: watchdog logs `au1000_tx_timeout`, resets/reinitializes the MAC, updates transmit timestamp, and wakes the queue.
