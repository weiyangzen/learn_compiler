# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-mac.h

## Purpose
This header defines Qualcomm EMAC MAC/DMA descriptor formats, ring and queue structures, descriptor bitfield helpers, DMA ordering enums, and the MAC-layer function interface used by the rest of the EMAC driver.

## Important APIs and Data Structures
- `enum emac_dma_order` and `enum emac_dma_req_block` describe DMA ordering and request block size configuration.
- `BITS_GET` and `BITS_SET` read and write little-endian descriptor bitfields.
- `struct emac_rrd` models a receive return descriptor and has accessor macros for RFD count, start index, VLAN tag, packet size, checksum failure, VLAN-present flag, update bit, and timestamp fields.
- `struct emac_tpd` models a transmit packet descriptor and has setter macros for buffer length, checksum offload, LSO/LSOv2, IPv4, frame type, DMA address, VLAN insertion, payload/checksum offsets, TCP header offset, MSS, and packet length.
- `struct emac_ring_header`, `struct emac_buffer`, `struct emac_rfd_ring`, `struct emac_rrd_ring`, `struct emac_rx_queue`, `struct emac_tpd_ring`, and `struct emac_tx_queue` define the in-memory and DMA ring state.
- Function prototypes expose MAC up/down/reset/stop, mode config, RX/TX processing, TX send, ring initialization/allocation/free, and multicast hash operations.

## Control Flow
The header establishes how `emac-mac.c` walks descriptor rings: RX uses RFD buffers filled by hardware and RRD completion descriptors consumed by software; TX uses TPD descriptors produced by software and consumed by hardware. Queue structures store MMIO mailbox register offsets, masks, and shifts so runtime code can update hardware indices without hard-coding queue zero details in every path.

## Dependencies
The header depends on Linux networking types such as `struct sk_buff`, `struct net_device`, `struct napi_struct`, `dma_addr_t`, and platform-device declarations that are available through the surrounding EMAC includes. It assumes little-endian descriptor storage and uses common kernel bit helpers such as `GENMASK`, `cpu_to_le32`, and `le32_to_cpu`.

## Integration Points
`emac-mac.c` is the primary implementation consumer. The main EMAC driver uses the prototypes for open/stop, transmit, receive polling, and ring lifecycle. `emac-ethtool.c` indirectly depends on ring counts held in the structures declared here.

## Risks
Descriptor bitfield macros mutate their first argument and assume valid bit ranges; incorrect use can silently corrupt descriptor words. Queue index masks and shifts must match the hardware registers selected in `emac_mac_rx_tx_ring_init_all()`. Ring structures contain raw DMA addresses and SKB pointers, so allocation/free paths must keep all fields coherent.

## Test and Build Signals
Build signals include successful compilation of all EMAC objects using this header. Runtime signals are correct RX/TX descriptor advancement, valid VLAN/checksum/TSO offload encoding, and no DMA mapping leaks across repeated interface up/down cycles.
