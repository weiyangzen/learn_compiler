# Research: sources/linux/drivers/net/ethernet/sun/niu.h

## Purpose

`niu.h` is the hardware contract and private state definition header for the Sun Neptune NIU Ethernet driver. It defines the register map, bit fields, descriptor layouts, ring metadata, classifier/VPD structures, link configuration state, parent-port topology, statistics containers, and DMA operation hooks used by the implementation file that programs Neptune hardware.

The file is declarative rather than executable: its control-flow role is to give the driver named offsets and masks for programming PIO, FZC, MAC, PCS/XPCS, MIF/MDIO, RX DMA, TX DMA, classifier, interrupt, PHY, and EEPROM/VPD blocks.

## Important APIs and Data Structures

- Register offset macros define the major NIU hardware address spaces: `PIO`, `FZC_PIO`, `FZC_MAC`, `FFLP`, `ZCP`, `DMC`, `TXC`, `PIO_LDSV`, interrupt mask regions, PROM, and PIM.
- Interrupt-related macros model logical device groups and logical devices through helpers such as `LDSV0(LDG)`, `LDG_IMGMT(LDG)`, `LD_IM0(IDX)`, `LD_IM1(IDX)`, `SID(LDG)`, and `LDG_NUM(LDN)`.
- MAC definitions cover both 10G XMAC and 1G BMAC hardware, including reset, status, mask, configuration, inter-packet gap, frame size, address, hash table, alternate address, pause, and counter registers.
- PCS/XPCS/MIF definitions provide register and frame encodings for link management. `MDIO_ADDR_OP`, `MDIO_READ_OP`, `MDIO_WRITE_OP`, `MII_READ_OP`, and `MII_WRITE_OP` encode management transactions into the MIF frame register format.
- RX completion and packet metadata are represented by `struct rx_pkt_hdr0`, `struct rx_pkt_hdr1`, and `RCR_ENTRY_*` bit fields. These describe packet type, zero-copy state, classifier/hash matches, VLAN/LLC indicators, error flags, L2 length, buffer size, and packet buffer address.
- TX metadata is represented by `struct tx_pkt_hdr`, `TXHDR_*` fields, and `TX_DESC_*` fields for checksum offload, header offsets, VLAN/LLC/IP version flags, descriptor ownership/marking, transfer length, and source address.
- `struct tx_ring_info` and `struct rx_ring_info` are the main software ring descriptors. They track producer/consumer indexes, DMA descriptor memory, mailboxes, packet/byte/error counters, channel numbers, refill thresholds, WRED thresholds, and interrupt mitigation settings.
- `struct niu_parent` models shared device state for multi-port hardware: physical port type map, per-port channel allocation, RDC tables, logical-device-group mapping, platform type, TCAM entries, classifier state, and PHY probe information.
- `struct niu` is the per-net-device state block. It links mapped registers, `net_device`, PCI/platform devices, parent state, feature flags, spinlock, DMA ops, MAC stats, RX/TX rings, interrupt groups, MAC/PCS offsets, PHY ops, link config, reset work, port identity, classifier, VPD, and virtual register mappings.
- `struct niu_ops` abstracts DMA allocation, free, map, unmap, and mapping-error checks. This lets the driver share higher-level ring logic across different bus/platform attachment modes.
- `struct niu_phy_ops` abstracts SERDES initialization, transceiver initialization, and link status probing.

## Control Flow

There are no functions with runtime control flow in this header except small index helpers/macros and the inline `niu_tx_avail()`. The expected driver flow implied by the definitions is:

1. Attachment code identifies the parent/platform type, VPD, port type, MAC type, and PHY type using `struct niu_parent`, `struct niu_vpd`, and the `NIU_FLAGS_*`/`PORT_*`/`PLAT_*` definitions.
2. Initialization maps register blocks and programs reset, interrupt, classifier, MAC, PCS/XPCS/MIF, RX DMA, and TX DMA registers using the offset/mask macros.
3. RX setup allocates and maps buffers, fills RBR descriptors, consumes RCR entries, decodes `RCR_ENTRY_*` and packet header fields, and updates `struct rx_ring_info`.
4. TX setup creates `struct tx_pkt_hdr` and TX descriptors, manages `prod`/`cons`, checks `niu_tx_avail()`, kicks TX DMA, and accounts completions through `struct tx_ring_info`.
5. Interrupt handling maps hardware logical devices to `struct niu_ldg` NAPI contexts, records LD status values, and uses ring/channel metadata to dispatch RX/TX/error work.
6. Link handling uses `struct niu_link_config`, `struct niu_phy_ops`, PCS/XPCS/MIF registers, and PHY register constants to initialize, poll, advertise, and report link state.

## Dependencies

This header assumes Linux networking and device-driver types/macros are visible before or alongside inclusion: `struct net_device`, `struct sk_buff`, `struct page`, `struct napi_struct`, `struct pci_dev`, `struct platform_device`, `struct work_struct`, `struct timer_list`, `struct list_head`, `atomic_t`, `spinlock_t`, `u8/u16/u32/u64`, `__le32`, `__le64`, `gfp_t`, `dma_data_direction`, `ETH_HLEN`, `NET_IP_ALIGN`, and VLAN table sizing such as `ENET_VLAN_TBL_NUM_ENTRIES`.

The register definitions encode Neptune-specific hardware behavior and depend on implementation code using the correct access width and endian conversions. Mailbox and descriptor structures are explicitly little-endian and, for DMA mailboxes, 64-byte aligned.

## Integration Points

- Netdevice integration is through `struct niu`, RX/TX ring state, NAPI groups in `struct niu_ldg`, and per-device stats in `union niu_mac_stats`.
- PCI and platform integration are both represented: `struct niu` contains `struct pci_dev *pdev`, `struct platform_device *op`, generic `struct device *device`, and parent identification can be PCI or Open Firmware based.
- DMA integration is abstracted by `struct niu_ops`, allowing callers to provide bus-specific coherent allocation and streaming map/unmap operations.
- PHY/link integration is split among MII/MDIO/XPCS/PCS register encodings, `struct niu_phy_ops`, `struct niu_link_config`, and PHY probe bookkeeping.
- Multi-port shared hardware integration is centralized in `struct niu_parent`, which owns shared classifier, TCAM, channel assignment, and logical-device-group mapping.
- Classifier integration uses alternate-MAC mappings, VLAN-to-RDC mappings, RDC tables, TCAM entries, and L2/L3 classifier key storage.

## Risks

- The file is dense with bit masks and shifts; one wrong offset, mask, endian conversion, or alignment assumption can misprogram hardware or corrupt DMA descriptors.
- RX/TX ring sizes are fixed maximums (`MAX_TX_RING_SIZE`, `MAX_RBR_RING_SIZE`, `MAX_RCR_RING_SIZE`) and ring wrap helpers assume indexes remain within configured pending/table sizes.
- Descriptor fields use 64-bit packed bit layouts; callers must consistently shift/mask values and convert to little endian at DMA boundaries.
- `niu_tx_avail()` depends on power-of-two ring arithmetic and assumes `prod`/`cons` are maintained correctly.
- Multi-port parent state is shared and protected by locks/refcounts in implementation code; incorrect ownership could corrupt classifier, TCAM, or channel maps across ports.
- Some constants encode board model strings and VPD version limits; platform detection code must handle unknown or invalid VPD robustly.

## Test and Build Signals

- A build signal is successful compilation of the NIU driver with this header included, validating that all hardware constants, struct fields, and external type dependencies match implementation expectations.
- Sparse/endian checking is important because descriptors and mailboxes use `__le32`/`__le64` while many register values are host `u64`.
- Runtime smoke signals would include successful probe, register mapping, VPD parsing, interrupt group setup, RX/TX ring allocation, link establishment for both 1G and 10G ports, and traffic through NAPI.
- Error-path signals include correct reporting and recovery for MAC/PCS/XPCS/MIF/RX DMA/TX DMA/system errors via the status/mask bits defined here.
