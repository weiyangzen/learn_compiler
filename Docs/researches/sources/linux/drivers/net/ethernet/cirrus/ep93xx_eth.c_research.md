# Research: sources/linux/drivers/net/ethernet/cirrus/ep93xx_eth.c

## Purpose
This file implements the platform Ethernet MAC driver for Cirrus EP93xx SoCs. It manages memory-mapped MAC registers, DMA descriptor and status rings, NAPI receive polling, transmit completion, MDIO/MII access, ethtool link settings, and Open Firmware platform binding for `cirrus,ep9301-eth`.

## Important APIs/data structures
The DMA structures are `struct ep93xx_rdesc`, `struct ep93xx_rstat`, `struct ep93xx_tdesc`, `struct ep93xx_tstat`, and the combined coherent `struct ep93xx_descs`. `struct ep93xx_priv` stores the memory resource, register base, IRQ, coherent descriptor block, RX/TX buffer arrays, RX/TX ring pointers, locks, netdev, NAPI object, MII state, and MDIO clock divisor.

Register access is wrapped by `rdb`, `rdw`, `rdl`, `wrb`, `wrw`, and `wrl`. Netdev operations are `ep93xx_open`, `ep93xx_close`, `ep93xx_xmit`, `ep93xx_ioctl`, `eth_validate_addr`, and `eth_mac_addr`. Ettool operations expose driver info, nway reset, link state, and MII link ksettings. Platform lifecycle is handled by `ep93xx_eth_probe` and `ep93xx_eth_remove`.

## Control flow
Probe obtains the memory resource and IRQ, maps registers, reads `phy-handle` and PHY `reg` from the device tree, allocates the netdev, reads the stored MAC from hardware, initializes MII callbacks, registers NAPI, reserves the memory region, and registers the netdev. Open allocates coherent descriptors and per-entry RX/TX buffers, enables NAPI, resets and starts hardware, initializes ring pointers/locks, requests the shared IRQ, unmasks global interrupts, and starts the queue.

`ep93xx_start_hw` resets the controller, programs MDIO divisor/preamble suppression, loads RX/TX descriptor and status ring base addresses and lengths, enables bus mastering and interrupt sources, enqueues all RX descriptors/status slots, writes the station MAC, programs maximum frame length, and enables RX/TX. `ep93xx_irq` reads and clears interrupt status; RX interrupts mask sources and schedule NAPI, while TX interrupts call `ep93xx_tx_complete`. `ep93xx_poll` drains RX status entries through `ep93xx_rx`, completes NAPI, re-enables interrupts, and returns consumed descriptors to hardware. `ep93xx_xmit` copies skb data into the next TX DMA buffer, fills the descriptor, increments pending count, stops the queue if full, and enqueues one TX descriptor. Close disables NAPI/queue/interrupts, resets hardware, frees IRQ, and unmaps buffers.

## Dependencies
The file depends on Linux platform device, OF, netdevice, etherdevice, ethtool, MII, NAPI, DMA mapping/coherent allocation, interrupt, and raw MMIO APIs. It is independent of `cs89x0.h`; the EP93xx register layout is defined locally in this file.

## Integration points
Primary integration is through `module_platform_driver(ep93xx_eth_driver)`, the OF match table, `struct net_device_ops`, `struct ethtool_ops`, `generic_mii_ioctl`, and NAPI. Device tree must provide the MMIO region, IRQ, and `phy-handle` with a PHY address.

## Risks
The RX and TX paths copy packets through preallocated fixed-size buffers rather than mapping skb data directly, so buffer sizing and DMA synchronization must stay exact. Error unwinding in probe calls `ep93xx_eth_remove`, so partially initialized fields must remain safe for cleanup. Open initializes ring pointers after `ep93xx_start_hw`, while descriptors are already visible to hardware; changes here should preserve ordering. The driver uses raw MMIO accessors, making endian/order assumptions hardware-specific. MDIO operations use short polling loops and return `0xffff` on timeout for reads.

## Test/build signals
Build signals include compilation with platform, OF, MII, DMA, NAPI, and ethtool support. Runtime signals include successful DT probe, printed MAC/IRQ line, valid MII link reporting, RX/TX counters increasing, no `hw failed to reset/start` messages, no descriptor entry mismatch messages, and queue wakeups after TX ring saturation.
