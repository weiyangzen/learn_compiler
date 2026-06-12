# Research: sources/linux/drivers/net/ethernet/cisco/enic/wq_enet_desc.h

## Purpose
This header defines the 16-byte ENIC Ethernet work/transmit queue descriptor and helpers for packing/unpacking DMA address, length, offload, VLAN, loopback, and completion flags.

## Important APIs/Data Structures
- `struct wq_enet_desc` contains address, length, MSS/loopback, header length/flags, and VLAN tag fields.
- `WQ_ENET_OFFLOAD_MODE_*` selects checksum, L4 checksum, or TSO modes.
- Bit masks/shifts define 14-bit length/MSS, 10-bit header length, offload mode, EOP, CQ entry, FCoE encap, VLAN insertion, and loopback.
- `wq_enet_desc_enc()` and `wq_enet_desc_dec()` convert between host values and little-endian descriptor fields.

## Control Flow
Transmit code encodes one descriptor per mapped SKB segment or TSO/checksum operation before advancing the WQ ring. Decode is available for inspection or tests.

## Dependencies
Uses Linux endian types. Higher-level callers provide validated DMA addresses, sizes, and offload metadata.

## Integration Points
Used by `enic_res.h` inline transmit descriptor wrappers, which are in turn used by ENIC TX posting code.

## Risks
Several fields are narrow and masked; oversized lengths, MSS, or header lengths will silently truncate if callers do not validate. Offload flag combinations must match firmware/hardware expectations.

## Test/Build Signals
Compilation with ENIC TX code validates layout. Runtime TX checksum, VLAN insertion, TSO, and completion behavior validate correct encoding.
