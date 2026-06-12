# Research: sources/linux/drivers/net/ethernet/pasemi/pasemi_mac.c

## Purpose
`pasemi_mac.c` is the main PA Semi PWRficient Ethernet MAC driver. It binds GMAC/XAUI PCI functions to Linux `net_device` instances, maps them to PA Semi DMA interfaces, owns TX/RX/checksum DMA rings, handles interrupts and NAPI polling, manages PHY link state, programs MAC registers, and implements MTU, address, RX mode, and module lifecycle operations.

## Important APIs/Data Structures
The file centers on `struct pasemi_mac` from `pasemi_mac.h`, with `mac->tx`, `mac->rx`, and optional checksum rings in `mac->cs[]`. Important entry points are the `net_device_ops` callbacks `pasemi_mac_open()`, `pasemi_mac_close()`, `pasemi_mac_start_tx()`, `pasemi_mac_set_rx_mode()`, `pasemi_mac_set_mac_addr()`, and `pasemi_mac_change_mtu()`. PCI integration is handled by `pasemi_mac_probe()`, `pasemi_mac_remove()`, `pasemi_mac_init_module()`, and `pasemi_mac_cleanup_module()`.

Register helpers wrap PA Semi platform APIs: `read_mac_reg()`, `write_mac_reg()`, `read_dma_reg()`, `write_dma_reg()`, and `write_iob_reg()`. Ring helpers and descriptor macros from the header are used throughout `pasemi_mac_setup_rx_resources()`, `pasemi_mac_setup_tx_resources()`, `pasemi_mac_clean_rx()`, `pasemi_mac_clean_tx()`, and `pasemi_mac_replenish_rx_ring()`. Large-MTU checksum offload uses `pasemi_mac_setup_csring()` and `pasemi_mac_queue_csdesc()`.

## Control Flow
Probe enables the PCI function, allocates an Ethernet device, locates the DMA controller and I/O bridge PCI devices, reads the MAC address from Open Firmware properties, maps the MAC PCI function to a DMA interface with `mac_to_intf()`, selects GMAC or XAUI by PCI device ID, installs NAPI/netdev/ethtool hooks, and registers the netdev.

Open programs TX pacing, allocates RX and TX DMA channels/rings, optionally allocates checksum rings for jumbo MTU, clears RMON counters, configures DMA timeout and interrupt thresholds, links the RX interface to the DMA channel, starts DMA channels, fills RX buffers, initializes MAC speed bits, attaches the PHY if available, starts the queue, enables NAPI, requests TX/RX IRQs, and starts the TX cleanup timer. RX and TX IRQ handlers schedule the shared NAPI poller; `pasemi_mac_poll()` cleans TX completions, receives packets up to budget, completes NAPI, and re-arms hardware packet-count interrupts.

TX maps the skb head and fragments, chooses hardware checksum flags for small IPv4 TCP/UDP partial checksums, queues checksum-channel descriptors for large MTU packets when needed, writes MAC TX and pointer descriptors, updates ring indices and software stats, and rings the DMA channel. RX consumes completed descriptors, decodes the 8-byte result descriptor, unmaps DMA, handles CRC errors, sets checksum state, pushes packets through GRO, clears descriptors/buffer slots, increments DMA producer state, replenishes buffers, and updates stats. Close stops PHY, timer, queue, and NAPI, drains rings, pauses TX/RX/RXINT DMA state machines, disables the MAC, frees IRQs, checksum rings, RX resources, and TX resources.

## Dependencies
This file depends on Linux PCI, netdevice, NAPI, PHY/OF MDIO, DMA mapping, skbuff, checksum, timer, interrupt, and ethtool infrastructure. It is PowerPC/PA Semi-specific through `<asm/pasemi_dma.h>`, `<asm/firmware.h>`, firmware LPAR detection, and PA Semi IOB/MAC/DMA register helpers. `pasemi_mac_ethtool_ops` is supplied by `pasemi_mac_ethtool.c`, while ring structures and register bit definitions come from `pasemi_mac.h`.

## Integration Points
The PCI table binds vendor `PCI_VENDOR_ID_PASEMI` devices `0xa005` and `0xa006`. Device tree properties `local-mac-address`, legacy string `mac-address`, and `phy-handle` are probe/open inputs. The Linux network stack enters through netdev ops, `ethtool_ops`, `napi_gro_receive()`, PHY link callbacks, and optional netpoll. The driver coordinates with the PA Semi DMA subsystem by allocating channels, rings, flags, and functions, and by programming RX/TX channel registers directly.

## Risks
The RX refill path calls `skb_reserve()` before checking the allocation result, which is a fragile ordering if allocation ever fails. TX error cleanup after DMA mapping failure unmaps with `dma_unmap_single()` for all entries, including fragment mappings that were created with `skb_frag_dma_map()`. Remove unconditionally frees `mac->tx->chan` and `mac->rx->chan`, which is sensitive to whether the netdev was opened and whether close already freed resources. Descriptor index arithmetic assumes power-of-two ring sizes and exact hardware ownership bits. Jumbo checksum rings add event handshaking between checksum and TX channels; ordering or ring-space mistakes can deadlock TX. The code has explicit TODOs for multicast, large MTU, and multiqueue limitations, and it relies on legacy PA Semi hardware semantics.

## Test/Build Signals
Build requires PA Semi PowerPC DMA headers and the companion ethtool object. Probe-time signals are successful DMA controller and I/O bridge discovery, a valid OF MAC address, successful DMA-interface mapping, and `register_netdev()` success. Runtime validation should cover open/close, PHY attach and link changes, TX/RX traffic, checksum offload for small and jumbo packets, MTU changes up to 9000, netpoll if enabled, interrupt rearming, and clean unload after both opened and never-opened devices.
