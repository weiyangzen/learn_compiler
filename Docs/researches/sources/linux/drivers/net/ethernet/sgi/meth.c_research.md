# Research: sources/linux/drivers/net/ethernet/sgi/meth.c

## Purpose
This file implements the SGI O2 built-in MACE Fast Ethernet platform driver. It programs the IP32 MACE Ethernet block, manages TX and RX DMA rings, performs simple MDIO PHY probing, handles interrupts, and exposes netdevice operations.

## Important APIs/Data Structures
`struct meth_private` stores platform device state, cached MAC/DMA control registers, PHY address, coherent TX ring, RX packet buffers, SKB/DMA tracking arrays, producer-consumer indices, multicast filter, and spinlock. Important functions include `meth_probe()`, `meth_open()`, `meth_release()`, `meth_reset()`, `meth_rx()`, `meth_tx()`, `meth_tx_cleanup()`, `meth_interrupt()`, `meth_tx_timeout()`, and `meth_set_rx_mode()`.

## Control Flow
Probe allocates and registers a netdev using the global `o2meth_eaddr` MAC and MACE IRQ. Open resets the MAC, probes the PHY, initializes TX and RX rings, requests IRQ, enables DMA, and starts the queue. Interrupt handling loops over pending low-byte interrupt status bits, handles errors, cleans completed TX packets, and drains RX threshold events. TX selects a descriptor format for short packets, one-page DMA, or two-page DMA, writes the producer pointer, and stops the queue if the ring is nearly full. Timeout resets hardware and rebuilds both rings.

## Dependencies
The file depends on Linux platform, netdevice, DMA, MII definitions, CRC32, interrupt, SKB APIs, and SGI IP32 headers `<asm/ip32/mace.h>` and `<asm/ip32/ip32_ints.h>`. It includes `meth.h` for descriptor layouts and register bit definitions.

## Integration Points
It integrates with the platform bus through `module_platform_driver(meth_driver)` and `MODULE_ALIAS("platform:meth")`. Netdevice integration is `meth_netdev_ops`. Hardware integration is direct access to the global `mace->eth` register block.

## Risks
The RX initialization uses `alloc_skb(..., 0)` without explicit failure checks before reserving space, so allocation failure would be hazardous. TX DMA mapping results are not stored in `tx_skb_dmas` and completion cleanup does not visibly unmap the mapped packet buffers in this file, which is a notable lifetime risk. The link speed update appears to set 100 Mbit based on `duplex` in one branch, which may be suspicious.

## Test/Build Signals
Build signals include `CONFIG_SGI_O2MACE_ETH`, SGI IP32 headers, and `meth.h`. Runtime signals include the probe revision message, IRQ request success, queue start/stop behavior, RX/TX stats, link mode changes from MDIO, and timeout recovery logs.
