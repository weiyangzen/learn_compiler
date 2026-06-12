# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_hw_def.h

## Purpose
`bnge_hw_def.h` defines the hardware-facing descriptor and completion layouts used by the Broadcom BNGE Ethernet driver data path. It is a low-level contract file: transmit descriptors, receive completions, aggregate completions, TPA completions, VLAN metadata, RSS hash fields, checksum bits, and error masks are encoded here so TX/RX handling code can parse or populate DMA rings consistently with firmware and device HSI definitions.

## Important APIs/Data Structures
- `struct tx_bd_ext` is the extended transmit descriptor payload for header size/flags, MSS, CFA action, and CFA metadata.
- `struct rx_cmp`, `struct rx_cmp_ext`, and `struct rx_agg_cmp` model base RX completions, extended RX completion metadata, and aggregate buffer completions.
- `struct rx_tpa_start_cmp` and related TPA macros decode start-of-aggregation completions for large receive offload/GRO/LRO paths.
- Descriptor masks such as `TX_BD_FLAGS_*`, `RX_CMP_FLAGS_*`, `RX_CMPL_ERRORS_*`, and `RX_CMP_METADATA*` are the bitfield definitions used by `bnge_txrx.c` and netdev/ring setup code.
- Helper macros such as `RX_CMP_L4_CS_OK()`, `RX_CMP_METADATA0_TCI()`, `RX_CMP_ENCAP()`, `RX_CMP_HASH_TYPE()`, `RX_CMP_V3_HASH_TYPE()`, and `TPA_AGG_AGG_ID()` provide endian-aware decoding for common RX decisions.

## Control Flow
This header has no executable control flow. Its definitions are consumed by descriptor initialization, NAPI polling, RX checksum/VLAN/RSS extraction, TPA aggregation handling, and TX descriptor construction. Runtime flow depends on callers reading completion type fields, then selecting the matching structure and masks from this header.

## Dependencies
- Requires Linux bit helpers such as `BIT()` and `GENMASK()`, endian types such as `__le32`, and conversion helpers such as `le32_to_cpu()` and `cpu_to_le32()`.
- Uses BNGE RSS capability state indirectly in `RX_CMP_V3_HASH_TYPE(bd, rxcmp)`, which expects a device object with `rss_cap` and the `BNGE_RSS_CAP_RSS_TCAM` flag.
- Complements `bnge_netdev.h`, which defines base `tx_bd`, `rx_bd`, and `tx_cmp` layouts and includes this file.

## Integration Points
- RX polling code uses the completion structures and macros to decide packet length, RSS hash validity/type, checksum validity, VLAN tag presence, encapsulation, and error handling.
- TX path uses the TX BD flag and metadata definitions when constructing long descriptors with offload, LSO, VLAN, CFA, or checksum state.
- `bnge_set_ring_params()` and ring initialization code rely on descriptor sizes from `bnge_netdev.h`, while this file supplies the semantic bit layout inside those descriptors and completions.
- Firmware/HW compatibility depends on these masks matching the HSI and silicon descriptor format exactly.

## Risks
- Any incorrect bit shift or mask can silently corrupt packet metadata, produce wrong checksum offload decisions, drop valid packets, or pass bad packets up the stack.
- Some macros compare little-endian fields directly after wrapping masks in `cpu_to_le32()`, while others convert to CPU order first; mixing these styles incorrectly in callers is a common source of endian bugs.
- The V3 RSS hash type macro changes decoding based on `BNGE_RSS_CAP_RSS_TCAM`; stale or wrong capability discovery will decode hash type from the wrong bits.
- TPA and aggregate identifiers are bounded by hardware tables; mismatches with `MAX_TPA`, bitmap sizes, or ring masks can cause buffer accounting errors.

## Test/Build Signals
- Build coverage comes from compiling the BNGE driver and any users that include `bnge_netdev.h`.
- Functional signals should include RX/TX traffic with VLAN tags, checksum offloads, encapsulated traffic, RSS hash reporting, and TPA/GRO/LRO enabled.
- Endian-sensitive validation is important on architectures where little-endian descriptor fields are not naturally CPU-endian.
- Runtime regressions are likely to surface as NAPI packet drops, checksum warnings, incorrect VLAN/RSS metadata, or TX/RX completion parsing failures.
