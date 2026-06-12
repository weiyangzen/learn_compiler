# Research: sources/linux/drivers/net/ethernet/lantiq_etop.c

## Purpose
This file implements the older Lantiq SoC ETOP Ethernet MAC driver using the XWAY DMA engine. It handles platform probe, fixed TX/RX DMA channels, MDIO bus creation, PHY attachment, NAPI RX/TX cleanup, MTU and MAC/filter programming, and module registration.

## Important APIs/Data Structures
- Global `ltq_etop_membase` is the MMIO base used by `ltq_etop_r32()`, `ltq_etop_w32()`, and `ltq_etop_w32_mask()`.
- `struct ltq_etop_chan` stores channel index, netdev, NAPI, `ltq_dma_channel`, skb ring, and TX cleanup cursor.
- `struct ltq_etop_priv` stores the netdev, platform device, Lantiq platform data, MII bus, channel array, DMA burst lengths, and lock.
- `ltq_eth_netdev_ops` wires open, stop, TX, MTU, PHY ioctl, MAC address, RX mode, queue selection, init, and timeout callbacks.
- `ltq_etop_ethtool_ops` exposes driver info and PHY link settings via PHY helpers.

## Control Flow
`init_ltq_etop()` registers the platform driver through `platform_driver_probe()`. `ltq_etop_probe()` maps the ETOP engine, allocates a multiqueue Ethernet netdev, reads `lantiq,tx-burst-length` and `lantiq,rx-burst-length`, adds NAPI instances for fixed TX channel 1 and RX channel 6, and registers the netdev. Netdev `.ndo_init` invokes `ltq_etop_init()`, which enables hardware, configures MII/RMII mode from platform data, enables CRC generation, initializes DMA channels, applies MTU/MAC/filter state, creates an MDIO bus, finds the first PHY, and connects it.

`ltq_etop_open()` opens DMA channels, enables IRQs and NAPI, starts the PHY, and starts TX queues. RX IRQs schedule the channel NAPI; `ltq_etop_poll_rx()` consumes completed descriptors and calls `ltq_etop_hw_receive()` to allocate a replacement skb, advance the ring, trim the DMA CRC, set protocol, and pass the packet upward. TX starts in `ltq_etop_tx()`, which pads small frames, maps skb data, fills an aligned DMA descriptor, advances the ring, and stops the queue if the next descriptor is owned. TX NAPI cleanup frees completed skbs and wakes the stopped queue. Close stops queues/PHY, disables NAPI, and closes DMA channels.

## Dependencies
- Lantiq-specific headers `lantiq_soc.h`, `lantiq_platform.h`, and `xway_dma.h`.
- Linux netdevice, PHY/MDIO, ethtool, DMA mapping, platform, property, spinlock, and MMIO APIs.
- Platform data `struct ltq_eth_data`, especially MAC address and `mii_mode`.
- XWAY DMA constants and helpers such as `LTQ_DESC_NUM`, `LTQ_DMA_OWN`, `ltq_dma_alloc_rx()`, and `ltq_dma_open()`.

## Integration Points
- Platform driver name is `ltq_etop`.
- Uses Linux PHYLIB by registering a private MDIO bus and connecting the first PHY found.
- Parent Kconfig/Makefile wiring is outside this file, but the driver depends on the Lantiq platform and XWAY DMA infrastructure.
- Exposes ethtool link-setting operations through the attached PHY.
- Multicast/promiscuous mode and MAC address changes directly program ETOP filter and destination-address registers.

## Risks
- `ltq_etop_alloc_skb()` maps with `dma_map_single()` and then overwrites the descriptor address with `CPHYSADDR()`, making DMA assumptions architecture-specific.
- MDIO read/write busy waits spin without timeout, so hardware faults can hang the caller.
- Error paths in hardware initialization may return after partial channel/IRQ allocation; cleanup coverage is important if modified.
- The driver uses one global MMIO base, so multiple ETOP instances would not be independently represented.
- TX timeout reinitializes hardware without full PHY/queue state reconstruction, so recovery behavior should be tested on real hardware.

## Test/Build Signals
- Compile requires the Lantiq SoC and XWAY DMA support paths that provide the included platform headers.
- Build coverage should exercise PHYLIB, module init/exit, and device property access.
- Runtime signals include successful burst-length property reads, MDIO PHY attachment, queue start/stop, DMA IRQ/NAPI traffic, MTU register updates, multicast filter toggling, and TX timeout recovery.
