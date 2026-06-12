# Research: sources/linux/drivers/net/ethernet/pasemi/pasemi_mac.h

## Purpose
`pasemi_mac.h` defines the PA Semi Ethernet driver's shared software state, descriptor-ring access macros, ring sizes, MAC type identifiers, and MAC configuration register offsets/bit fields used by `pasemi_mac.c` and `pasemi_mac_ethtool.c`.

## Important APIs/Data Structures
The main structures are `struct pasemi_mac_txring`, `struct pasemi_mac_rxring`, `struct pasemi_mac_csring`, `struct pasemi_mac`, and `struct pasemi_mac_buffer`. TX and RX rings embed `struct pasemi_dmachan` as their first member, carry lock-protected producer/consumer indices, and reference software metadata arrays. RX rings also own the hardware RX buffer ring and its DMA address. Checksum rings carry two DMA event flags and a function ID for large-MTU checksum work.

Descriptor helpers include `TX_DESC()`, `TX_DESC_INFO()`, `RX_DESC()`, `RX_DESC_INFO()`, `RX_BUFF()`, and `CS_DESC()`. `RING_USED()` and `RING_AVAIL()` provide wraparound accounting. Register definitions include `PAS_MAC_CFG_PCFG`, `PAS_MAC_CFG_MACCFG`, address registers, TX pacing, RMON counter offsets, and the DMA channel binding register `PAS_MAC_IPC_CHNL`.

## Control Flow
This header has no executable control flow, but its layout determines runtime behavior in the driver. Ring sizes must be powers of two because the descriptor macros mask indices with `size - 1`. The MAC type constants select GMAC versus XAUI programming paths. The `PAS_MAC_CFG_*` bit fields are composed in link adjustment, open, promiscuous mode changes, MTU changes, and MAC address writes.

## Dependencies
It includes Linux ethtool, netdevice, spinlock, and PHY headers, and it assumes PA Semi DMA types/macros are visible to translation units that include it. The register constants are paired with PA Semi platform register accessor functions included by the C files.

## Integration Points
`pasemi_mac.c` consumes almost every field and macro for lifecycle, DMA ring setup, packet I/O, and register programming. `pasemi_mac_ethtool.c` uses ring sizes, ring accounting, `struct pasemi_mac`, and `PAS_MAC_RMON()`. The ring structs are also coupled to PA Semi DMA allocation because the DMA channel member must remain first for the allocation pattern used in the driver.

## Risks
Changing structure layout, especially moving `struct pasemi_dmachan` away from the first field, can break `pasemi_dma_alloc_chan()` users. Ring size changes must preserve power-of-two constraints and descriptor-increment assumptions. `RING_AVAIL()` returns total size minus used entries and leaves no explicit reserved slot, so callers must keep their own guard space. Register bit definitions are hardware ABI constants; incorrect masks or shifts would silently misprogram the MAC.

## Test/Build Signals
Compile-time coverage comes from successful builds of both PA Semi Ethernet C files against this header. Runtime signals are sane ring occupancy values in ethtool, correct link speed/duplex bits after PHY changes, successful MTU max-frame programming, and RMON counter reads matching hardware behavior.
