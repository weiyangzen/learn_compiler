# Research: sources/linux/drivers/net/ethernet/amd/au1000_eth.h

## Purpose

This header defines the software and MMIO data structures for the Alchemy Au1x00 Ethernet driver. It supplies ring counts, buffer sizing, multicast limits, timeout values, coherent-buffer descriptors, hardware DMA register layouts, MAC register layout, and the driver's private per-device state.

## Important APIs/Data Structures

- Constants `NUM_RX_DMA` and `NUM_TX_DMA` define the four hardware RX and TX descriptor registers.
- Constants `NUM_RX_BUFFS`, `NUM_TX_BUFFS`, `MAX_BUF_SIZE`, `ETH_TX_TIMEOUT`, and `MULTICAST_FILTER_LIMIT` size the software buffer pool and runtime policy.
- `struct db_dest` describes a coherent packet buffer with freelist linkage, virtual address, and DMA address.
- `struct tx_dma` and `struct rx_dma` mirror the hardware DMA register layout for status, buffer status/address, and TX length.
- `struct mac_reg` mirrors MAC control, address, multicast hash, MII, flow-control, and VLAN tag registers.
- `struct au1000_private` ties together buffer descriptors, hardware register-ring pointers, active buffers, RX/TX indexes, MAC/PHY state, MMIO mappings, coherent allocation, lock, and debug message level.

## Control Flow

- The header has no executable code. `au1000_eth.c` uses these structures during probe to allocate and split the coherent buffer pool, map hardware DMA registers into `rx_dma_ring` and `tx_dma_ring`, and store per-device state in `netdev_priv()`.
- Runtime RX/TX flow depends on `rx_head`, `tx_head`, `tx_tail`, and the `rx_db_inuse`/`tx_db_inuse` arrays remaining synchronized with hardware descriptor registers.

## Dependencies

- Linux kernel types `u32`, `dma_addr_t`, `spinlock_t`, and `struct mii_bus`.
- The Au1x00 MACDMA register layout and the driver's fixed four-descriptor hardware model.
- Direct inclusion by `au1000_eth.c`.

## Integration Points

- `struct au1000_private` is allocated as the private area of each `net_device`.
- `struct mac_reg` is overlaid on the MAC MMIO resource and accessed through `readl()`/`writel()` in the implementation.
- `struct tx_dma` and `struct rx_dma` pointers are derived from the MACDMA MMIO resource by `au1000_setup_hw_rings()`.
- `struct db_dest` bridges the coherent DMA allocation and the hardware descriptor registers.

## Risks

- Hardware descriptors are represented as normal structure pointers to MMIO; field ordering and padding must exactly match hardware.
- `MAX_BUF_SIZE` is fixed at 2048, so the driver is implicitly constrained to standard Ethernet-sized buffers rather than jumbo frames.
- The freelist and in-use arrays have no independent bounds metadata; code must use the constants consistently.
- `u32 *vaddr` for packet data is typed as 32-bit words even though packet copies treat it as byte-addressable memory.

## Test/Build Signals

- Build signal: `au1000_eth.c` validates all layout definitions and field names.
- Runtime signal: correct RX/TX data movement, multicast filtering, and MAC address programming indicate that MMIO structure layouts match hardware.
- Probe signal: successful coherent allocation and hardware-ring setup require `NUM_*` and `MAX_BUF_SIZE` to agree with the implementation.
