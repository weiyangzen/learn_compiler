# Research: sources/linux/drivers/net/ethernet/synopsys/dwc-xlgmac.h

## Purpose

This header is the shared internal contract for the Synopsys DesignWare Core Enterprise Ethernet XLGMAC driver. It defines driver identity strings, descriptor/ring sizing constants, register bit helpers, the central private state, hardware capability records, DMA descriptor state, per-channel NAPI state, and operation tables used by the XLGMAC implementation files.

## Important APIs/Data Structures

- `struct xlgmac_pdata` is the top-level driver context. It ties the netdev and device objects to MAC register mappings, hardware/descriptor operation tables, hardware feature discovery, DMA channel/ring counts, coalescing state, flow-control settings, VLAN filtering state, RSS configuration, PHY speed, and device naming.
- `struct xlgmac_hw_ops` is the hardware abstraction table. It covers device init/exit, DMA interrupt control, Tx/Rx enablement, descriptor operations, MAC address and RX mode programming, checksum/VLAN/flow-control/RSS programming, coalescing conversion, DMA threshold/PBL settings, MMC stats, and XLGMII speed setup.
- `struct xlgmac_desc_ops` abstracts descriptor allocation, teardown, Tx SKB mapping, Rx buffer mapping, descriptor unmapping, and ring initialization.
- `struct xlgmac_channel` represents a DMA channel with its own register base, interrupt number, NAPI instance, optional Tx timer, and Tx/Rx rings.
- `struct xlgmac_ring`, `struct xlgmac_desc_data`, `struct xlgmac_pkt_info`, and the Tx/Rx desc-data structs track circular DMA descriptor state, per-packet metadata, SKB mappings, page-backed Rx buffers, saved incomplete Rx state, BQL accounting, VLAN tags, RSS hash values, and timestamps.
- `struct xlgmac_hw_features` mirrors discovered hardware capability registers, including checksum offload, timestamping, FIFO sizes, DMA width, DCB, split-header, TSO, RSS, traffic-class count, queue/channel count, PPS outputs, and auxiliary timestamp inputs.
- `XLGMAC_GET_DESC_DATA`, `XLGMAC_GET_REG_BITS`, and `XLGMAC_SET_REG_BITS` provide local helper macros for ring indexing and bitfield manipulation.

## Control Flow

- Platform-specific probe code is expected to collect resources into `struct xlgmac_resources` and enter `xlgmac_drv_probe()`, which consumes this header's private-data and ops contracts.
- Initialization fills `xlgmac_pdata.hw_ops` with `xlgmac_init_hw_ops()` and `xlgmac_pdata.desc_ops` with `xlgmac_init_desc_ops()`, then uses those callbacks to allocate channels/rings, initialize descriptors, discover hardware features, configure MAC/DMA state, and attach netdev and ethtool ops.
- Tx flow is represented by `xlgmac_pkt_info`, `xlgmac_desc_ops.map_tx_skb()`, descriptor reset/start callbacks, and `xlgmac_hw_ops.dev_xmit()`. Ring `cur` and `dirty` indices track producer and completion progress.
- Rx flow uses preallocated page state in `xlgmac_ring.rx_hdr_pa` and `rx_buf_pa`, descriptor data in `xlgmac_rx_desc_data`, `xlgmac_hw_ops.dev_read()`, and saved state in `xlgmac_desc_data.state` when a packet spans work-budget boundaries or context descriptors are not yet ready.
- Interrupt/NAPI flow is modeled per channel through `struct xlgmac_channel`, the `enum xlgmac_int` interrupt IDs, `enable_int`/`disable_int`, channel IRQ storage in `xlgmac_pdata`, and coalescing fields such as `tx_usecs`, `tx_frames`, `rx_riwt`, and `rx_frames`.

## Dependencies

- Kernel networking and DMA APIs: `net_device`, `sk_buff`, NAPI, VLAN constants, DMA mapping, page allocation, BQL-related packet/byte accounting, PHY speed state, and `netdev_features_t`.
- Kernel utility APIs: workqueues, timers, mutexes, bit operations, endian helpers, and timecounter/timestamp support.
- Companion XLGMAC implementation files provide the definitions for the declared functions, fill the operation tables, implement netdev/ethtool ops, and program register definitions kept outside this header.
- The header assumes descriptor rings have power-of-two descriptor counts because `XLGMAC_GET_DESC_DATA()` masks an index with `dma_desc_count - 1`.

## Integration Points

- Probe/remove integration is through `xlgmac_drv_probe()` and `xlgmac_drv_remove()`.
- Netdev integration is through `xlgmac_get_netdev_ops()` and feature fields in `xlgmac_pdata`.
- Ethtool integration is through `xlgmac_get_ethtool_ops()`, RSS state, coalescing fields, hardware feature reporting, MMC stats, and debug dump helpers.
- Hardware-specific code integrates by implementing the callbacks in `struct xlgmac_hw_ops` and `struct xlgmac_desc_ops`; generic paths can then call through those tables without embedding register layout assumptions.

## Risks

- The header is a high-fanout ABI inside the driver. Changing structure fields or callback signatures can break multiple implementation files at once.
- Descriptor indexing assumes ring sizes compatible with bitmask wrapping. Non-power-of-two descriptor counts would corrupt ring lookup.
- `struct xlgmac_hw_features` contains a duplicated `dcb` field name in the provided source, which is a compile-time structural issue if this exact header is built as C.
- DMA and SKB lifetime are split across `xlgmac_ring_buf`, `xlgmac_desc_data`, and page allocation records. Incorrect use of the map/unmap callbacks risks DMA leaks or use-after-unmap.
- Coalescing and interrupt fields are shared between device-wide and per-channel state, so changes must preserve the distinction between global device IRQ and per-channel IRQ modes.

## Test/Build Signals

- Build signal: any compilation unit including this header must successfully type-check all structure definitions and operation-table signatures.
- Probe signal: `xlgmac_drv_probe()` should be able to initialize `xlgmac_pdata`, discover hardware features, allocate rings, and register netdev/ethtool ops.
- Runtime signal: successful Tx/Rx requires descriptor rings to advance `cur` and `dirty` without queue stalls, NAPI poll storms, or DMA fatal bus errors in `xlgmac_stats`.
- Ethtool signal: RSS, coalescing, link settings, MMC statistics, and feature reporting should reflect fields defined here.
