# Research: sources/linux/drivers/net/ethernet/sun/sungem.h

## Purpose
This header is the hardware contract for the Sun GEM Ethernet driver. It defines the GEM register map, interrupt and configuration bit fields, MII/PCS/PHY constants, descriptor formats, ring sizing rules, and the private `struct gem` runtime state used by the implementation.

## Important APIs/Data Structures
Important data structures are `struct gem_txd`, `struct gem_rxd`, `struct gem_init_block`, `enum gem_phy_type`, `enum link_state`, and `struct gem`. TX descriptors contain a control word and DMA buffer address, while RX descriptors contain status and buffer address fields. `struct gem` tracks MMIO registers, RX/TX ring indices, NAPI, FIFO sizing, pause thresholds, link state, PHY identity, descriptor block, SKB arrays, DMA address, PCI device, netdevice, and optional Open Firmware node.

Key macros define top-level global registers (`GREG_*`), TX/RX DMA registers (`TXDMA_*`, `RXDMA_*`), Wake-on-LAN registers, MAC registers, MIF management registers, PCS/Serialink registers, PROM layout, Broadcom PHY registers, descriptor control masks, ring sizes, and ring helper macros such as `NEXT_TX`, `NEXT_RX`, `TX_BUFFS_AVAIL`, `RXDCTRL_FRESH`, and `found_mii_phy`.

## Control Flow
The header does not execute logic, but it encodes the sequence constraints the driver must follow. Global reset uses `GREG_SWRST_*` bits and must be polled until clear before programming other GEM units. TX DMA is driven by descriptor table programming, `TXDMA_KICK`, and completion state mirrored through `GREG_STAT_TXNR`. RX DMA requires descriptors to be posted four at a time, aligned, and then announced through `RXDMA_KICK`.

MAC configuration has explicit ordering rules: TX or RX enable bits must be cleared and observed as zero before changing most MAC configuration bits. Hash and address filter programming are similarly gated by filter enable bits. MIF accesses can use frame mode or bit-bang mode, while PCS registers provide link and serial interface state.

## Dependencies
The definitions assume Linux kernel networking, DMA, PCI, and optional Open Firmware contexts supplied by the driver using this header. The PHY constants complement standard MII definitions and include Broadcom-specific register details. Descriptor fields use little-endian 64-bit words, so callers depend on endian-aware accessors.

## Integration Points
The corresponding GEM driver uses this header to program PCI/global interrupt handling, DMA rings, MAC filtering, pause flow control, MII/PCS link management, Wake-on-LAN, and descriptor ownership. The `struct gem` layout is the central private data embedded behind a `struct net_device` in that implementation.

## Risks
Many definitions are hardware ABI: incorrect masks, shifts, ring sizes, or ordering rules can cause DMA corruption, missed interrupts, or wedged MAC state. RX descriptors have special constraints: four-at-a-time posting, no wrap across certain alignment boundaries, and advisory ownership bits. TX descriptors lack an ownership bit, so the driver must rely on kick/completion indices. The duplicate `MAC_MCCFG_RPE` define is harmless but easy to trip over during edits.

## Test/Build Signals
Build coverage comes from compiling the Sun GEM driver that includes this header. Useful runtime signals are successful reset polling, TX completion through `GREG_STAT_TXNR`, RX posting in aligned groups, interrupt masking/ack behavior, multicast hash programming, MII/PCS link changes, checksum descriptor fields, and Wake-on-LAN capability paths.
