# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/defines.h

## Purpose
This header defines VF-side hardware constants, device IDs, descriptor layouts, bit masks, link-speed encodings, and error codes for the `ixgbevf` driver. It is the low-level contract between VF driver code and the virtualized Intel ixgbe hardware interface.

## Important APIs/Data Structures
- Device IDs cover physical VF IDs and Hyper-V style IDs for 82599, X540, X550, X550EM_x, X550EM_a, and E610 VF variants.
- `typedef u32 ixgbe_link_speed` plus `IXGBE_LINK_SPEED_*` constants encode supported VF link speeds.
- Queue and descriptor constraints include `IXGBE_VF_MAX_TX_QUEUES`, `IXGBE_VF_MAX_RX_QUEUES`, descriptor multiple requirements, and buffer granularity.
- Rx descriptor status/error and packet-type constants include `IXGBE_RXD_STAT_*`, `IXGBE_RXDADV_STAT_*`, `IXGBE_RXDADV_ERR_*`, and IPsec packet types.
- `union ixgbe_adv_tx_desc`, `union ixgbe_adv_rx_desc`, and `struct ixgbe_adv_tx_context_desc` define the hardware descriptor memory layouts used by Tx, Rx, checksum, segmentation, VLAN, RSS, and IPsec paths.
- Advanced Tx command fields such as `IXGBE_ADVTXD_DTYP_DATA`, `IXGBE_ADVTXD_DCMD_*`, `IXGBE_ADVTXD_TUCMD_*`, and `IXGBE_ADVTXD_POPTS_*` are consumed by transmit descriptor construction.

## Control Flow
There is no executable control flow. The constants and layouts are expanded at compile time into the VF driver’s data path, setup path, ethtool register tests, IPsec offload, and descriptor helpers.

## Dependencies
- Expects Linux fixed-width and endian types such as `u32`, `__le32`, and `__le64` to be available through including headers.
- The register names referenced here correspond to VF register accessors and hardware definitions used by the other ixgbevf files.

## Integration Points
- `ixgbevf.h` uses the queue limits, descriptor structures, Tx flags, buffer-size policy, and descriptor access macros built around these definitions.
- `ethtool.c` uses register masks, descriptor limits, link-speed constants, EITR limits, and register-test masks.
- `ipsec.c` uses IPsec Rx packet-type bits and advanced Tx IPsec fields.
- Main Tx/Rx code uses descriptor layout unions to read writeback fields and populate transmit descriptors.

## Risks
- Descriptor structs must exactly match hardware layout and endian expectations; changing field order or type size would corrupt DMA-visible rings.
- Some register macros are repeated for Rx/Tx enable masks. Duplicates are harmless when equal but can hide divergence if one copy is changed later.
- Packet-type and status bits feed checksum, VLAN, RSS, and IPsec classification. Mislabeling a bit can cause silent data-path misclassification.
- Device ID omissions can prevent supported VFs from binding or selecting the correct board descriptor.

## Test/Build Signals
- Any compile of `ixgbevf` exercises these constants heavily because descriptor and register macros are used across the driver.
- Runtime signals include successful probe for each device ID family, correct ethtool link-speed reporting, stable Tx/Rx descriptor processing, RSS hash reporting, VLAN handling, checksum offload, and IPsec packet recognition.
