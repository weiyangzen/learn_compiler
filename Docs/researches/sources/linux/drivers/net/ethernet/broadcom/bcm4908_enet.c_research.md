# Research: sources/linux/drivers/net/ethernet/broadcom/bcm4908_enet.c

## Purpose

`bcm4908_enet.c` implements a platform Ethernet driver for the Broadcom BCM4908 Gigabit Ethernet block. It handles MMIO register access, UMAC initialization, fixed-size DMA RX/TX rings, NAPI polling, IRQ handling, netdev operations, OF-based probe/remove, and module registration for compatible device tree nodes.

## Important APIs and Data Structures

- `struct bcm4908_enet_dma_ring_bd` is the packed hardware buffer descriptor with control/length/status and buffer address words.
- `struct bcm4908_enet_dma_ring_slot` stores the software object behind a descriptor: RX fragment or TX skb, length, and DMA address.
- `struct bcm4908_enet_dma_ring` tracks one RX or TX channel: direction, read/write indices, descriptor count, register block offsets, NAPI object, coherent descriptor memory, DMA address, and slots.
- `struct bcm4908_enet` is netdev private data containing the device, netdev, MMIO base, optional separate TX IRQ, and RX/TX ring state.
- `bcm4908_enet_netdev_ops` exposes `open`, `stop`, `start_xmit`, MAC address setting through `eth_mac_addr`, and MTU change.
- OF matching uses compatible string `"brcm,bcm4908-enet"`.

## Control Flow

Probe allocates an Ethernet netdev, maps registers, obtains the RX IRQ and optional TX IRQ, sets a 32-bit coherent DMA mask, allocates coherent descriptor rings plus slot arrays, loads the device-tree MAC address or randomizes one, installs netdev ops, sets MTU limits, adds RX and TX NAPI contexts, registers the netdev, and stores driver data.

Open requests the RX IRQ and optional TX IRQ, initializes the UMAC for the current MTU and 1 Gbps status, resets DMA state, allocates/maps all RX buffers, initializes RX/TX DMA channel registers, enables UMAC TX/RX, enables DMA master mode, enables NAPI/interrupts, enables the RX ring, marks carrier on, and starts the queue.

Transmit reclaims TX completions opportunistically when there is no separate TX IRQ, checks for at least one spare descriptor, maps the skb, writes a descriptor with OWN/SOP/EOP/APPEND_CRC and optional wrap, accounts with BQL, enables the TX ring, advances the write index, and returns `NETDEV_TX_OK`. TX NAPI polling walks completed descriptors, unmaps and frees skbs, updates BQL and netdev stats, reenables TX interrupts, and wakes the queue if needed.

RX NAPI polling checks descriptor ownership, copies the old slot aside, allocates a replacement RX buffer before unmapping the completed one, advances the ring, validates length and SOP/EOP bits, builds an skb from the fragment, strips FCS, sets protocol, delivers it with `netif_receive_skb`, updates stats, completes NAPI when under budget, reenables RX interrupts, and re-enables the RX channel because hardware may disable it when descriptors run out.

Stop stops the queue/carrier, disables NAPI, resets queue accounting, disables RX/TX DMA rings, frees RX buffers, and releases IRQs. Remove unregisters the netdev, deletes NAPI objects, and frees descriptor rings.

## Dependencies

This file depends on Linux platform-device, OF, netdev, NAPI, DMA mapping, interrupt, skb fragment, VLAN/ethernet, and module APIs. It includes `bcm4908_enet.h` for ENET/DMA register and descriptor bit definitions and `unimac.h` for UMAC command and frame-length registers.

## Integration Points

- Device tree provides MMIO resources, `"rx"` IRQ, optional `"tx"` IRQ, compatible string, and optional Ethernet MAC address.
- The Linux netdev stack interacts through `register_netdev`, netdev ops, NAPI, queue/carrier APIs, and BQL.
- DMA mapping APIs provide coherent descriptor rings and streaming mappings for RX fragments/TX skb data.
- UMAC integration is through `UMAC_CMD` and `UMAC_MAX_FRAME_LEN` offsets from `unimac.h`.
- Register layout and descriptor bit contracts are shared with `bcm4908_enet.h`.

## Risks

- TX ring wrap handling uses `ring->length - 1` as the wrap boundary in some checks, while RX uses the full length in polling; descriptor reservation rules are subtle and should be tested on wrap.
- `bcm4908_enet_open` calls `bcm4908_enet_dma_init` without checking its return value in the visible code path, so RX allocation failure during open can leave partial state if not handled elsewhere.
- IRQ freeing in stop calls `free_irq(enet->irq_tx, enet)` even when `irq_tx` is negative, which depends on the platform path avoiding stop in that configuration or kernel behavior tolerating it.
- The driver forces 1 Gbps link/carrier state and does not show phylib integration in this file, so real link-state handling depends on the surrounding hardware design.
- DMA address writes cast to 32-bit values; the probe sets a 32-bit coherent mask, but streaming mappings also need to stay addressable.
- RX replacement-before-unmap is robust for ring continuity but makes allocation failures visible as receive stalls/drops.

## Test and Build Signals

Build signals include successful compilation with `bcm4908_enet.h` and `unimac.h`, valid OF match table emission, and no unresolved DMA/NAPI/platform symbols. Runtime signals include successful OF probe, IRQ acquisition, descriptor alignment check, register mapping, netdev registration, open/close without leaks, RX/TX packet flow, NAPI completion and interrupt reenabling, queue wake after TX reclaim, MTU update reflected in UMAC max frame length, and clean remove.
