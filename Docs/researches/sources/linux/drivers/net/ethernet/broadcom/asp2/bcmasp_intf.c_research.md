# Research: sources/linux/drivers/net/ethernet/broadcom/asp2/bcmasp_intf.c

## Purpose

`bcmasp_intf.c` implements each ASP 2.0 Ethernet netdevice interface. It owns per-port resource mapping, netdev creation/destruction, open/stop, TX/RX DMA ring setup, NAPI polling, PHY connection and link adjustment, multicast/unicast receive filter programming, checksum offload command generation, suspend/resume per interface, and WOL MAC programming.

## Important APIs/data structures

The file operates on `struct bcmasp_intf`, `struct bcmasp_desc`, `struct bcmasp_tx_cb`, and `struct bcmasp_pkt_offload` from `bcmasp.h`. `bcmasp_netdev_ops` wires netdev entry points: open, stop, start_xmit, tx_timeout, set_rx_mode, get_phys_port_name, PHY ioctl, MAC address change, and stats64.

Ring constants come from `bcmasp_intf_defs.h`: `DESC_RING_COUNT`, `DESC_RING_SIZE`, `RING_BUFFER_SIZE`, and per-channel register offsets. RX uses a coherent descriptor ring plus a contiguous streaming data ring that hardware writes into; packets are copied into page-pool backed SKBs before delivery. TX uses a coherent descriptor ring plus `tx_cbs` to reclaim DMA mappings and SKBs.

## Control flow

`bcmasp_interface_create()` parses the port `reg`, `brcm,channel`, PHY mode, PHY handle or fixed link, maps per-interface MMIO resource pointers, validates PHY mode/port combinations, loads or generates the MAC address, assigns netdev and ethtool ops, enables checksum/SG/RX checksum features, reserves headroom for offload commands, and enables software IRQ coalescing defaults.

Open allocates RX streaming pages, RX/TX coherent descriptor rings, and TX callbacks, enables the shared clock, initializes the netif, connects PHY if requested, resets and initializes UniMAC, initializes TX/RX rings, enables hardware channels, enables NAPI/IRQs, starts PHY, and starts the queue. Stop disables TX, deinitializes NAPI/IRQs/MAC/PHY/RX/TX, frees buffers, disconnects PHY, disables internal or external PHY mode, disables interface clocks, and drops the parent clock.

TX maps the skb head and fragments, optionally prepends checksum offload commands, fills descriptors with SOF/EOF/interrupt flags, writes a memory barrier, advances the valid pointer register, and stops the queue if the ring is near full. TX NAPI reclaims descriptors up to the hardware read pointer, unmaps DMA, consumes the skb on the last fragment, updates stats, and wakes the queue.

RX NAPI reads the hardware valid pointer, checks descriptor flags, synchronizes the streaming DMA buffer for CPU, builds a page-pool backed skb, copies packet bytes, removes the hardware alignment pad and optional FCS, sets checksum state, delivers via GRO, updates stats, advances read pointers, and re-enables RX IRQ when the budget is not exhausted.

## Dependencies

The file depends on `bcmasp.h`, `bcmasp_intf_defs.h`, phylib, OF MDIO/fixed-link helpers, Broadcom PHY flags, clocks, DMA APIs, page pool helpers, NAPI/GRO, IPv4/IPv6/TCP/UDP helpers, and netdevice feature APIs.

## Integration points

`bcmasp.c` calls interface create/destroy and suspend/resume and provides IRQ, clock, WOL, and filter helpers. `bcmasp_ethtool.c` attaches through `bcmasp_ethtool_ops`. The hardware integration spans UniMAC, RGMII/EPHY, TX SPB, RX EDPKT, UMAC2FB, and pause-control register blocks.

## Risks

Ring pointer arithmetic is central and uses last-byte/first-byte hardware conventions, so off-by-one errors can corrupt DMA ownership. RX copies from a DMA streaming ring into separate page-pool SKBs; this avoids handing DMA pages upward but costs a copy and requires correct `dma_sync_single_for_cpu()` and ring-buffer read updates. Checksum offload mutates skb headroom and falls back to `skb_checksum_help()` if unsupported. PHY interface handling includes a documented Broadcom STB RGMII mode quirk that intentionally remaps RGMII/RGMII_TXID for dedicated PHY drivers. Shutdown and suspend paths must keep NAPI, IRQs, PHY, WOL, and clocks in a consistent order.

## Test/build signals

Build signals include clean compilation with page pool and phylib enabled. Runtime tests should cover netdev registration, open/stop loops, DHCP/basic traffic, fragmented skb TX, IPv4/IPv6 TCP and UDP checksum offload, RX checksum, multicast and unicast filter exhaustion fallback to promiscuous mode, fixed-link and external/internal PHY modes, EEE link changes, suspend/resume with and without WOL, and stats64 consistency under traffic.
