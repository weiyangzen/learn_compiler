# Research: sources/linux/drivers/net/ethernet/marvell/pxa168_eth.c

## Purpose
`pxa168_eth.c` is a platform Ethernet driver for the Marvell PXA168 10/100 controller. It owns MMIO register programming, RX/TX DMA descriptor rings, NAPI receive processing, PHY/SMI management, multicast hash filtering, netdev operations, ethtool operations, probe/remove, and basic power hooks.

## Important APIs and Data Structures
- `struct rx_desc` and `struct tx_desc` describe hardware RX/TX DMA descriptors with command/status, length, buffer pointer, and next-descriptor pointer fields.
- `struct pxa168_eth_private` is the per-netdev state: platform device, PHY configuration, RX/TX ring indices/counts, descriptor memory, SKB arrays, NAPI, retry timer, MDIO bus, clock, MMIO base, and hash-table DMA memory.
- Netdev operations include open/stop, start_xmit, set_rx_mode, set_mac_address, validate_addr, PHY ioctl, change_mtu, TX timeout, and optional netpoll.
- Ettool operations expose driver info, nway reset, link, timestamp info, and PHY link settings.
- Platform driver operations include probe, remove, shutdown, and optional PM stubs.
- MDIO/SMI methods `pxa168_smi_read()` and `pxa168_smi_write()` implement Clause 22 register access over the controller SMI register.

## Control Flow
Probe enables the clock, allocates the netdev, maps MMIO, gets the IRQ, sets netdev and ethtool operations, reads or generates the MAC address, obtains platform data or device-tree PHY configuration, initializes NAPI and refill timer, registers an MDIO bus, initializes hardware, and registers the netdev.

Open scans/connects the PHY if needed, requests the IRQ, initializes RX and TX descriptor rings, refills RX SKBs, enables NAPI, starts the PHY, writes current descriptor pointers, enables interrupts and the MAC, and starts RX DMA.

TX allocates the next TX descriptor, maps the SKB for DMA, writes descriptor length and buffer pointer, marks it owned by DMA with CRC/padding/interrupt flags, starts TX DMA, updates stats, and stops the queue when ring space is nearly exhausted. TX completion is reclaimed from NAPI via `txq_reclaim()`.

Interrupt handling reads and clears interrupt cause, records TX work and RX work, disables interrupts, and schedules NAPI. The NAPI poll reclaims TX descriptors, wakes the queue when space returns, processes RX descriptors up to budget, refills RX SKBs, completes NAPI when possible, and re-enables interrupts.

RX processing consumes CPU-owned descriptors, unmaps DMA, updates stats, drops errored or multi-descriptor packets, strips the trailing FCS by using `byte_cnt - 4`, sets protocol, and submits packets through `netif_receive_skb()`.

Stop resets the port, disables interrupts, disables NAPI, deletes the refill timer, frees IRQ, and deinitializes RX/TX rings. Remove cancels timeout work, frees the hash table, disconnects PHY, unregisters/frees MDIO, unregisters the netdev, and frees it.

## Dependencies
- Linux platform device, OF, clock, MMIO, DMA mapping, PHY/MDIO, NAPI, netdevice, ethtool, timer, workqueue, and module APIs.
- Platform data from `<linux/pxa168_eth.h>` and optional device-tree properties `phy-handle`, `port-id`, and PHY mode.
- Hardware register layout and bit definitions are local to the file.

## Integration Points
- Registers as `platform:pxa168_eth` and matches `marvell,pxa168-eth`.
- Linux PHY framework supplies link adjustment and ethtool link settings.
- The controller's MAC filter hash table is kept coherent with netdev MAC and multicast list updates.
- NAPI coordinates interrupt moderation and RX/TX completion work.

## Risks
- In probe, `platform_get_irq()` stores the return in `err`, but `BUG_ON(dev->irq < 0)` checks `dev->irq` before assigning it; negative non-defer IRQ errors may not be handled cleanly.
- TX maps SKBs without checking `dma_mapping_error()`.
- RX deinit frees SKBs without DMA unmapping in the visible cleanup path, which is risky for descriptors still mapped from `rxq_refill()`.
- Several paths use `BUG_ON()`, including port number validation and TX ring invariants, which can turn device or configuration errors into kernel panics.
- PM suspend/resume stubs return `-ENOSYS` when `CONFIG_PM` is enabled, so system sleep support is incomplete.
- MTU change reopens the device after stopping it and logs a fatal error if reopen fails, but still returns `0`.

## Test and Build Signals
- Build must cover platform, OF, PHYLIB, DMA, and netdevice APIs and should compile both PM and non-PM variants.
- Probe tests should validate platform-data and device-tree paths, missing PHY handle behavior, MAC-address fallback, and MDIO registration.
- Runtime tests should cover open/stop cycles, TX/RX traffic, multicast/promiscuous mode, MTU changes, PHY link changes, TX timeout restart, and low-memory RX refill timer behavior.
- DMA debug and lockdep are useful signals for descriptor unmap correctness and netdev queue locking.
