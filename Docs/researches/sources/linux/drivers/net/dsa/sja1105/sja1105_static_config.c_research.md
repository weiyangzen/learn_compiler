# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_static_config.c

## Purpose

This file implements the SJA1105/SJA1110 static configuration serializer. It converts the driver's in-memory table entries into the exact packed bit layout expected by the switch, calculates CRCs, validates mandatory table relationships, exports per-chip table operation arrays, and provides allocation/resizing helpers for static configuration tables.

## Important APIs/Data Structures

- `sja1105_pack`, `sja1105_unpack`, and `sja1105_packing` are generic bitfield helpers used by all table serializers.
- `sja1105_crc32` calculates the Ethernet-style CRC used for static configuration tables and table headers.
- Per-entry packing functions encode shared and chip-specific layouts for general params, L2 lookup, L2 forwarding, MAC config, VLAN lookup, VL tables, retagging, CBS, XMII params, schedule tables, and SJA1110 PCP remapping.
- `sja1105_table_header_packing` and `sja1105_table_header_pack_with_crc` serialize table headers and insert the computed table CRC.
- `sja1105_static_config_check_valid`, `sja1105_static_config_get_length`, and `sja1105_static_config_pack` are the main validation/serialization entry points.
- `sja1105e_table_ops`, `sja1105t_table_ops`, `sja1105p_table_ops`, `sja1105q_table_ops`, `sja1105r_table_ops`, `sja1105s_table_ops`, and `sja1110_table_ops` define table sizes, maximum counts, and packing callbacks per switch family.
- `sja1105_static_config_init`, `sja1105_static_config_free`, `sja1105_table_delete_entry`, and `sja1105_table_resize` manage table ownership.

## Control Flow

- Packing starts at `sja1105_static_config_pack()`, which writes the device ID, iterates configured tables, emits a packed table header, emits all entries through the table's `ops->packing` callback, and writes table CRCs.
- Validation runs through `sja1105_static_config_check_valid()`. It rejects unsupported TTEthernet setup, malformed VL dependencies, missing mandatory L2/VLAN/XMII/MAC/general tables, table overflows, and frame-memory overcommit.
- Length calculation in `sja1105_static_config_get_length()` mirrors packing by adding the device ID plus table header and entry sizes for all present tables.
- Table op arrays are selected by probe-time chip identification elsewhere, then this file's common helpers operate through the generic `struct sja1105_table_ops` interface.
- Resize/delete helpers allocate new storage with the unpacked entry size, copy surviving entries, and update `entry_count`.

## Dependencies

- Uses `linux/packing.h` style `PACK`/`UNPACK` operation semantics through `enum packing_op`.
- Depends on the declarations, table IDs, structs, limits, and device IDs in `sja1105_static_config.h`.
- Integrates with kernel allocation helpers (`kcalloc`, `krealloc`, `kfree`) and standard integer/bit operations.
- The static config generated here is consumed by higher SJA1105 code that performs SPI reloads and dynamic table accesses.

## Integration Points

- Main switch setup and reload code builds `struct sja1105_static_config` tables, then calls these helpers to validate and serialize the binary static configuration.
- TAS and VL modules populate schedule and virtual-link tables whose packing callbacks are defined here.
- Dynamic config code can reuse some entry packing functions exported by this file for common static/dynamic table formats.
- Error reporting maps `sja1105_config_valid_t` values through `sja1105_static_config_error_msg`.

## Risks

- Bit numbering and packed sizes are hardware contracts. A wrong start/end bit or chip-specific packing callback silently corrupts switch configuration.
- Validation only catches known structural issues; callers still need to populate semantically coherent tables before packing.
- Table op arrays are repetitive and chip-specific, so changing one family without the matching size/count adjustment can create buffer-length mismatches.
- Resize/delete helpers manipulate raw table storage; incorrect entry sizes or caller-owned pointers would lead to leaks or corrupted tables.
- Frame-memory accounting depends on constants and partitioning assumptions shared with higher-level VL/CBS logic.

## Test/Build Signals

- Build signal: this file must compile with all exported packing callbacks matching prototypes in `sja1105_static_config.h`.
- Static validation signal: invalid configs should return a non-OK `sja1105_config_valid_t` and a useful string from `sja1105_static_config_error_msg`.
- Serialization signal: packed output length should match `sja1105_static_config_get_length()` and table CRCs should be accepted by the hardware during static config upload.
- Integration signal: SJA1105 TAS, VL, VLAN, MAC, L2, and XMII setup paths should reload without hardware CRC or table-format errors.

