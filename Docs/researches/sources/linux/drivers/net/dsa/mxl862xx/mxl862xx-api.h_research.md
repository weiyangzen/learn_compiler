# Research: sources/linux/drivers/net/dsa/mxl862xx/mxl862xx-api.h

## Purpose

This header defines the packed firmware API payload structures and enums used by the MxL862xx DSA driver. It is the schema layer for commands sent through `mxl862xx_api_wrap()`.

## Important APIs and Data Structures

- MDIO relay and register modification payloads: `struct mdio_relay_data` and `struct mxl862xx_register_mod`.
- MAC table payloads: add, remove, read, query, and clear structures plus `enum mxl862xx_mac_table_filter` and `enum mxl862xx_mac_clear_type`.
- Bridge and bridge-port payloads: allocation/config structures, bridge config masks, forwarding modes, bridge port config masks, egress meter indexes, marking/remarking enums, and p-mapper structures.
- Global configuration payload: `struct mxl862xx_cfg`.
- Extended VLAN and VLAN filter payloads: filter/treatment enums, allocation/config structures, and TCI mask enums.
- Special tag, CTP, STP, firmware version, port type, and RMON counter structures.
- All payload structs are packed and use fixed-width little-endian fields such as `__le16`, `__le32`, and `__le64`.

## Control Flow

The header has no runtime control flow. It defines binary layouts and symbolic values that command-building code fills before passing buffers to the host transport.

## Dependencies

It depends on Linux bit macros and Ethernet address length definitions. Its layouts are coupled to firmware expectations and to command IDs in `mxl862xx-cmd.h`. Endianness conversion must be handled by users before transport.

## Integration Points

The MxL862xx core driver uses these structures with command IDs such as bridge allocation, MAC table operations, extended VLAN setup, VLAN filter setup, special tag setup, STP state, firmware version, and RMON counters. `mxl862xx-host.c` transports these packed buffers over MDIO MMD registers.

## Risks

Packed ABI structures must match firmware exactly; field order, width, endian type, and padding are critical. Some fields are masks controlling partial updates, so wrong mask values can leave intended fields unchanged or modify unrelated settings. Large RMON and bridge-port structures are prone to stale data if callers do not initialize them. `MXL862XX_PORTMAP_FLAG` changes the interpretation of `port_id`.

## Test and Build Signals

Build validates type availability and users' field references. Runtime validation requires firmware command tests for MAC learning, bridge/bridge-port setup, VLAN filtering/treatment, STP states, special tag configuration, firmware version reads, and RMON counter reads. CRC-protected host transport failures may indicate payload size or layout mismatches.
