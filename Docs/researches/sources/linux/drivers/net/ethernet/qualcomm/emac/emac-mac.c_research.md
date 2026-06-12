# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-mac.c

## Purpose
This file implements the Qualcomm EMAC MAC and DMA datapath. It programs MAC mode, descriptor rings, TX/RX queues, DMA ordering and burst behavior, link-dependent MAC start/stop, multicast hashing, RX descriptor refill and packet delivery, TX descriptor construction with checksum/TSO/VLAN offloads, TX completion, and ring allocation/free.

## Important APIs and Data Structures
- Public lifecycle functions are `emac_mac_reset()`, `emac_mac_up()`, `emac_mac_down()`, `emac_mac_stop()`, `emac_mac_mode_config()`, `emac_mac_rx_tx_ring_init_all()`, `emac_mac_rx_tx_rings_alloc_all()`, and `emac_mac_rx_tx_rings_free_all()`.
- Public datapath functions are `emac_mac_rx_process()`, `emac_mac_tx_process()`, and `emac_mac_tx_buf_send()`.
- Multicast helpers `emac_mac_multicast_addr_set()` and `emac_mac_multicast_addr_clear()` manage the 64-bit hash table.
- Internal descriptor structures are defined in `emac-mac.h`: TPD for TX, RFD for RX buffers, RRD for RX completions, and queue/ring wrappers.
- `struct emac_skb_cb` stores per-SKB TX metadata in `skb->cb`.

## Control Flow
Bring-up resets ring indices, programs MAC/DMA/ring registers, refills RX descriptors, connects the PHY with `emac_adjust_link()`, enables interrupts, starts the PHY, enables NAPI, and starts the netdev queue. Link-up through `emac_adjust_link()` starts EMAC queues and configures speed, duplex, and flow control; link-down stops MAC traffic and signals SGMII. RX processing reads the hardware consume index, consumes updated RRDs, unmaps the matching RFD buffer, drops packets with serious RRD error bits, prepares SKB protocol/checksum/VLAN metadata, passes packets to GRO, updates process index, and refills RFDs. TX send prepares TPD offload fields, maps header/fragments, marks the last descriptor, accounts the netdev queue, stops the queue if descriptor space is low, and writes the produce index. TX completion reads the hardware consume index, unmaps DMA, frees completed SKBs, completes netdev queue accounting, and wakes the queue when space recovers.

## Dependencies
The file depends on Linux TCP/IP/IPv6/VLAN/checksum APIs, DMA mapping, PHYLIB, netdev/NAPI queue APIs, CRC32 multicast hashing, MMIO helpers, and EMAC definitions in `emac.h` and `emac-sgmii.h`. It also depends on register constants declared in the driver and descriptor macros declared in `emac-mac.h`.

## Integration Points
The main EMAC netdev open/stop paths call MAC up/down and ring allocation/free. Interrupt and NAPI paths call RX/TX process functions. The SGMII layer is notified on link changes through `emac_sgmii_link_change()`. Ettool ring and pause changes trigger reinitialization that flows through this MAC code. Netdev feature flags influence VLAN strip, RX checksum, TX checksum, and TSO behavior.

## Risks
DMA mapping and descriptor rollback are critical: failed TX mapping rewinds `produce_idx`, unmaps already mapped descriptors, and frees the SKB. RX supports only one RFD per packet; multi-RFD completions are logged and not handled. Descriptor ring sizing and index masks must match hardware registers. `emac_tx_fill_tpd()` leaves the SKB pointer only on the last buffer, so completion logic depends on correct last-descriptor marking. Link change races are mitigated by disabling interrupts before PHY disconnect in `emac_mac_down()`.

## Test and Build Signals
Runtime validation should include interface up/down, PHY link transitions at 100/1000 speeds, multicast and promiscuous mode changes, RX checksum and VLAN tag delivery, TX checksum offload, IPv4 and IPv6 TSO, descriptor exhaustion and queue wakeup, NAPI RX processing, and clean DMA unmap/free on stop. Build signals are successful linkage with main EMAC, SGMII, PHY, and ethtool objects.
