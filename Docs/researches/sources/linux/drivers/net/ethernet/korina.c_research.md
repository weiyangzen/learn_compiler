# Research: sources/linux/drivers/net/ethernet/korina.c

## Purpose
This file implements the IDT RC32434 Korina on-chip Ethernet controller driver. It manages platform probe, EMAC and DMA register mapping, coherent descriptor rings, MII management, RX NAPI, TX completion interrupts, multicast filtering, media polling, timeout restart, and ethtool link reporting.

## Important APIs/Data Structures
- `struct eth_regs` maps the Korina Ethernet MAC register block.
- `struct dma_desc` and `struct dma_reg` describe DMA descriptors and per-channel DMA control/status registers.
- `struct korina_private` stores mapped registers, rings, skb arrays, DMA addresses, ring cursors, IRQs, lock, NAPI, timer, MII state, restart work, and clock-derived MII frequency.
- `korina_netdev_ops` provides open, stop, TX, RX mode, timeout, MII ioctl, address validation, and MAC address callbacks.
- `netdev_ethtool_ops` provides driver info, link status, and link settings through MII helpers.

## Control Flow
`korina_probe()` allocates an Ethernet netdev, chooses a platform or device-tree MAC address, enables the optional `mdioclk`, maps named `emac`, `dma_rx`, and `dma_tx` resources, allocates coherent TX/RX rings, initializes NAPI/MII state, registers the netdev, starts the media timer, and initializes restart work. `korina_open()` calls `korina_init()`, which aborts existing DMA, resets/enables the MAC, allocates and primes rings, starts RX DMA, configures filters, station addresses, frame parameters, MII clock, FIFO threshold, media state, NAPI, and the TX queue. It then requests RX and TX DMA IRQs.

RX IRQs mask DMA status and schedule NAPI. `korina_poll()` calls `korina_rx()`, which walks completed RX descriptors, validates whole-packet and error bits, allocates replacement skbs, unmaps DMA, strips CRC, sends packets through GRO, updates stats, and re-arms descriptors. TX starts in `korina_send_packet()`, which maps the skb, links descriptors into the active chain, and kicks `dmandptr` when needed. TX IRQs call `korina_tx()` to reclaim descriptors, update TX/error stats, unmap DMA, free skbs, clear DMA status, and restart queued chains. `korina_tx_timeout()` schedules `korina_restart_task()` to quiesce IRQ/NAPI, free rings, reinitialize the device, and restore multicast filters.

## Dependencies
- Linux platform device, netdevice, etherdevice, skb, DMA mapping, NAPI, MII, ethtool, CRC32, clocks, timers, workqueue, and MMIO APIs.
- Device tree matching for `idt,3243x-emac`, named IRQs `rx` and `tx`, and named MMIO resources.
- Optional platform data for the MAC address and optional `mdioclk` clock.
- Generic MII helpers handle MDIO ioctls and ethtool link settings.

## Integration Points
- Registers as a platform driver named `korina`.
- Exposes a normal Ethernet netdev using RX NAPI, TX interrupt cleanup, and `mii_if_info` link management.
- Device tree/platform firmware supplies resources, interrupts, MAC address, and clock.
- Multicast and promiscuous settings are translated into Korina ARC/hash registers.
- Optional `CONFIG_NET_POLL_CONTROLLER` adds netpoll polling through the TX DMA interrupt path.

## Risks
- DMA status writes require inverted/masked semantics noted in the file header; incorrect acknowledgement can lose or repeat interrupts.
- `korina_mdio_wait()` appears to poll for busy set rather than clear, so this helper is sensitive to hardware semantics and timeout behavior.
- RX descriptor handling assumes single-descriptor packets because the FD bit is unreliable on RC32434; changing this could reintroduce errata issues.
- Open error cleanup frees rings but does not undo every action from `korina_init()` in the same shape as close, so failure paths deserve care.
- Restart work disables IRQs and reinitializes rings; races with close/remove must be controlled by canceling work and freeing IRQs in order.

## Test/Build Signals
- Built by the parent Ethernet Makefile when `CONFIG_KORINA` is enabled.
- Compile coverage should include `CONFIG_OF` and optional `CONFIG_NET_POLL_CONTROLLER`.
- Runtime signals include successful resource mapping, netdev registration, MII link polling, RX/TX DMA IRQ activity, multicast filter changes, TX timeout restart, and stable traffic across open/close cycles.
