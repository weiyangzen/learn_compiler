# Research: sources/linux/drivers/nvmem/layouts/sl28vpd.c

## Purpose
This file implements an NVMEM layout parser for Kontron SMARC-sAL28 VPD data, exposing serial number and base MAC address cells after validating the VPD header and CRC.

## Important APIs/data structures
`struct sl28vpd_header` contains magic and version. `struct sl28vpd_v1` defines the version 1 table: header, 15-byte serial number, base MAC address, and CRC8. `sl28vpd_v1_entries` lists static cells. `sl28vpd_mac_address_pp()` validates and offsets MAC addresses by cell index.

## Control flow
Probe assigns `sl28vpd_add_cells()` and registers the layout. The add-cells routine reads the header, checks magic `'V'` and version `1`, reads the full v1 structure, computes CRC8 with polynomial `0x07`, compares it to the stored CRC, obtains the layout DT node, and adds the serial-number and base-mac-address cells to the parent NVMEM provider.

## Dependencies
The parser depends on CRC8, Ethernet address helpers, NVMEM consumer/provider APIs, OF helpers, and layout driver registration macros.

## Integration points
It binds to `kontron,sl28-vpd` under an NVMEM provider's layout node. The generated cells are consumed through normal NVMEM APIs, with MAC consumers able to request indexed addresses through the cell index argument.

## Risks
Only version 1 VPD is supported. CRC mismatch prevents cell creation. MAC post-processing rejects invalid Ethernet addresses and negative indexes. Static cell offsets require the packed structure to match the on-media VPD layout exactly.

## Test/build signals
Build signals require `CONFIG_NVMEM_LAYOUT_SL28_VPD` and CRC8. Runtime signals include successful layout probe, valid magic/version checks, CRC8 validation, two added cells, and correct indexed MAC address reads.
