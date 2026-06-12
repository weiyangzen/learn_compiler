# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_lan_tx_rx.h

## Purpose
`ice_lan_tx_rx.h` defines the hardware ABI for ICE LAN Rx/Tx descriptors and queue contexts. It provides descriptor structs, bit masks, enum values, and queue-context layouts used to program and interpret LAN receive, transmit, Flow Director filter, timestamp, and TxTime operations.

## Important APIs/Data Structures
- Rx descriptors: `union ice_32byte_rx_desc`, `union ice_32b_rx_flex_desc`, `struct ice_32b_rx_flex_desc_nic`, and `struct ice_32b_rx_flex_desc_nic_2`.
- Flow Director filter programming descriptor: `struct ice_fltr_desc` plus `ICE_FXD_FLTR_*` field masks and writeback status masks.
- Rx descriptor profile and metadata enums: `enum ice_rxdid`, `enum ice_flex_mdid_pkt_flags`, `enum ice_flex_rx_mdid`, and `enum ice_flg64_bits`.
- Rx status/error masks include packet type, packet length, header length, and status/error bit offsets.
- Rx queue context: `struct ice_rlan_ctx` plus header-split enums.
- Tx data and context descriptors: `struct ice_tx_desc`, `struct ice_tx_ctx_desc`, descriptor dtype enum, command-bit enums, length-field masks, and offload/tunnel fields.
- Tx queue context: `struct ice_tlan_ctx`.
- Tx timestamp and TxTime support: `struct ice_ts_desc`, `ICE_TS_DESC()`, `struct ice_txtime_ctx`, and TxTime limits/defaults.

## Control Flow
This header has no executable flow. Driver data paths and queue setup code use these definitions to format descriptors, decode hardware writebacks, and pack/unpack queue contexts.

## Dependencies
- Uses Linux endian integer types such as `__le16`, `__le32`, and `__le64`.
- Uses bit helpers such as `BIT_ULL()` and `GENMASK()`.
- Relies on ICE-wide constants including `ICE_BYTES_PER_WORD` and `ICE_BYTES_PER_DWORD`.
- Hardware queue-context packing/unpacking code elsewhere must agree with the field order and shift constants in this header.

## Integration Points
- Rx path interprets writeback descriptors using RxDID profiles, status bits, packet lengths, RSS hash, flow ID, VLAN tags, timestamps, and checksum/error flags.
- Tx path builds data/context descriptors using command, offset, length, TSO, tunnel, VLAN, timestamp, and switch fields.
- Queue setup uses `ice_rlan_ctx`, `ice_tlan_ctx`, and `ice_txtime_ctx` to configure receive queues, transmit queues, and launch-time queues.
- Flow Director uses `struct ice_fltr_desc` and associated bitfields for filter programming and completion status.
- Timestamping code uses `struct ice_ts_desc` and TxTime fields to read completion timestamps and configure fetch profiles.

## Risks
- Descriptor layouts are hardware ABI; padding, field order, endian annotations, and bit positions must not be changed casually.
- Several macros encode maximum field sizes for offsets and header lengths; data-path callers must validate packets before descriptor construction.
- RxDID profile assumptions must match hardware/profile programming or the driver will decode metadata incorrectly.
- Queue context fields often use scaled units, such as base addresses in 128-byte units, so callers must shift consistently.
- The header provides masks but not bounds checking; misuse can silently corrupt descriptor fields.

## Test/Build Signals
- Build signals include successful compilation of Rx/Tx data path and queue setup code against these definitions.
- Functional validation includes Rx packet reception with RSS/VLAN/checksum/timestamp metadata, Tx checksum/TSO/tunnel/VLAN offloads, Flow Director filter programming, queue context setup, and TxTime timestamp handling.
- Static analysis should focus on descriptor packing, endian conversions, maximum field sizes, and alignment assumptions.
