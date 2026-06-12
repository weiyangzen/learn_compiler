# Research: sources/linux/drivers/nvmem/layouts/onie-tlv.c

## Purpose
This file implements an NVMEM layout parser for ONIE Type-Length-Value EEPROM tables. It validates the ONIE table and adds NVMEM cells for recognized TLV fields.

## Important APIs/data structures
`struct onie_tlv_hdr` models the `TlvInfo` header with version and data length. `struct onie_tlv` models each TLV field. `onie_tlv_cell_name()` maps known TLV type numbers to cell names. `onie_tlv_mac_read_cb()` adjusts MAC address cells by cell index. The layout driver is `onie_tlv_layout`.

## Control flow
Probe sets `layout->add_cells` to `onie_tlv_parse_table()` and registers the layout with the NVMEM core. Parsing reads and validates the header, checks maximum length, reads the whole table, verifies the final CRC TLV using JAMCRC semantics, then iterates TLV entries. Recognized types become `nvmem_cell_info` records with offsets into the underlying NVMEM device, lengths from TLV fields, optional OF child node links, and optional post-processing.

## Dependencies
The parser depends on NVMEM consumer/provider APIs, OF helpers, CRC32, Ethernet address helpers for MAC post-processing, and the layout bus macros/types.

## Integration points
It binds to `onie,tlv-layout` under an NVMEM provider's `nvmem-layout` node. Cells are added to the parent provider through `nvmem_add_one_cell()`, so normal NVMEM consumers can request fields such as `product-name`, `serial-number`, `mac-address`, and `crc32`.

## Risks
The TLV iteration uses bounds checks but `continue` for unknown cell names occurs before advancing `offset`, which can stall parsing on an unknown type. CRC validation rejects tables without a final type `0xfe` CRC field. Cell offsets depend on the table starting at offset zero. MAC post-processing assumes the stored field is a valid Ethernet address-sized buffer.

## Test/build signals
Build signals require `CONFIG_NVMEM_LAYOUT_ONIE_TLV` and CRC32. Runtime signals include layout probe on `onie,tlv-layout`, header/version validation, CRC success/failure messages, generated cells for known TLV fields, and MAC address index adjustment through `#nvmem-cell-cells`.
