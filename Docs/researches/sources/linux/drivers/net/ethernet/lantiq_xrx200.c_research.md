# Research: sources/linux/drivers/net/ethernet/lantiq_xrx200.c

## Purpose
This file implements the Lantiq/Intel XRX200 PMAC Ethernet netdev using the Lantiq XWAY DMA engine. It manages platform resources, PMAC header/control registers, RX/TX DMA channels, NAPI polling, dynamic MTU buffer sizing, and netdev registration.

## Important APIs/Data Structures
- `struct xrx200_chan` stores TX reclaim cursor, NAPI state, `ltq_dma_channel`, RX buffer or TX skb arrays, multi-buffer RX skb chaining state, and parent private pointer.
- `struct xrx200_priv` stores the clock, RX/TX channels, RX buffer sizes, netdev, device pointer, and PMAC MMIO base.
- `xrx200_netdev_ops` provides open, stop, TX, MTU change, MAC address, and address validation callbacks.
- PMAC register macros define IPG and header-control bits for adding/removing CRC, status headers, and special tags.
- DMA sizing helpers derive max frame length, DMA buffer size, and skb allocation size from MTU.

## Control Flow
`xrx200_probe()` allocates an Ethernet netdev, sets MTU limits and default RX buffer sizes, maps the PMAC resource, gets named RX/TX IRQs, enables a clock, chooses a device-tree or random MAC address, initializes DMA, enables the clock gate, configures PMAC IPG/header-control behavior, adds RX/TX NAPI, and registers the netdev. `xrx200_dma_init()` initializes the ETOP DMA port, allocates and primes the RX ring, requests RX/TX IRQs, and allocates the TX channel.

`xrx200_open()` enables TX and RX NAPI/DMA, flushes stale bootloader packets after a short delay, enables RX IRQs, and wakes the queue. RX IRQs disable DMA IRQs, schedule NAPI, and acknowledge. `xrx200_poll_rx()` walks completed RX descriptors and `xrx200_hw_receive()` allocates a replacement fragment, builds an skb from the old fragment, chains fragments for packets spanning descriptors, submits completed packets with `netif_receive_skb()`, and updates stats. TX maps padded skb data, handles burst alignment, fills one DMA descriptor, advances the descriptor index, stops the queue when full, and accounts BQL. TX NAPI frees completed skbs, clears descriptors, updates stats/BQL, and wakes the queue.

## Dependencies
- Linux platform, netdevice, etherdevice, interrupt, clock, delay, VLAN, OF net, OF platform, and DMA APIs.
- Lantiq `xway_dma.h` for descriptor layout, channel allocation, IRQ handling, and DMA port initialization.
- Device tree compatible `lantiq,xrx200-net`, named IRQs `rx` and `tx`, one PMAC MMIO resource, and a clock.

## Integration Points
- Registers as a platform driver named `lantiq,xrx200-net`.
- Presents a standard Ethernet netdev with NAPI RX and TX completion paths.
- Integrates with device tree for MAC address, resources, interrupts, and clock.
- Uses XWAY DMA channel 0 for RX and channel 1 for TX.
- BQL integration uses `netdev_sent_queue()` and `netdev_completed_queue()`.

## Risks
- RX multi-descriptor chaining relies on SOP/EOP bits and `skb_head`; malformed descriptor sequences could leak fragments or dereference missing head state.
- `xrx200_dma_init()` cleanup checks `priv->chan_rx.skb[i]` while RX storage is `rx_buff`, which is easy to misread and risky for maintenance.
- MTU growth reallocates RX buffers while optionally closing/reopening DMA; failure paths must preserve old MTU sizing and ring consistency.
- DMA address burst alignment subtracts an offset from the mapped address, so descriptor length/offset correctness is hardware-sensitive.
- PMAC header-control flags define wire-format assumptions for CPU port traffic and must match switch/PPE configuration.

## Test/Build Signals
- Built by the parent Ethernet Makefile when `CONFIG_LANTIQ_XRX200` is enabled.
- Compile coverage requires XWAY DMA and OF platform support.
- Runtime signals include successful clock enable, PMAC register setup, RX/TX IRQ scheduling, NAPI completion and IRQ reenable, BQL accounting, MTU increase/decrease tests, and traffic after bootloader stale-packet flushing.
