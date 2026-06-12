# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_static_config.h

## Purpose

This header defines the SJA1105/SJA1110 static configuration ABI used inside the driver: table IDs, packed sizes, maximum entry counts, device IDs, table entry structures, serializer operation descriptors, validation result codes, and helper prototypes for packing and managing static config tables.

## Important APIs/Data Structures

- Constants such as `SJA1105_NUM_PORTS`, `SJA1110_NUM_PORTS`, `SJA1105_NUM_TC`, entry-size macros, maximum table counts, frame-memory limits, and device/part IDs describe the supported switch families.
- Hardware block IDs (`BLKID_*`) and driver table indices (`enum sja1105_blk_idx`) map logical tables to on-wire static configuration blocks.
- Table entry structs model schedule, schedule params, VL lookup/policing/forwarding, L2 lookup/policing/forwarding, VLAN lookup, MAC config, retagging, CBS, XMII params, general params, AVB params, and SJA1110 PCP remapping.
- `struct sja1105_table_ops` binds a packing callback, unpacked entry size, packed entry size, and maximum entry count.
- `struct sja1105_table` stores one table's operations, entry count, and entry buffer.
- `struct sja1105_static_config` groups the device ID and all static tables.
- Prototypes expose packing, CRC, validation, initialization, cleanup, table resize/delete, and common per-entry packing functions.

## Control Flow

- Probe/setup code selects one exported `*_table_ops` array for the detected chip, then initializes `struct sja1105_static_config` through `sja1105_static_config_init()`.
- Feature modules fill `config.tables[BLK_IDX_*]` using the structs defined here.
- The config is checked with `sja1105_static_config_check_valid()` and serialized with `sja1105_static_config_pack()`.
- Table entries are packed through the callback stored in `struct sja1105_table_ops`, so callers do not branch on chip family for every field.

## Dependencies

- Includes `<linux/packing.h>` and Linux type headers for `u64`, `u32`, `size_t`, and `enum packing_op`.
- Provides shared declarations for SJA1105 core, SPI/static reload, dynamic config, TAS, and VL implementation files.
- Hardware-specific sizes and IDs are derived from the SJA1105/SJA1110 static configuration format.

## Integration Points

- `sja1105_static_config.c` implements the declared table op arrays and helpers.
- TAS code uses schedule-related structs and limits to generate gate control schedules.
- VL code uses VL lookup, policing, forwarding, and parameter structs to offload stream filters and gate actions.
- Main switch setup code relies on general, L2, VLAN, MAC, XMII, CBS, and retagging structures to build the initial static configuration.

## Risks

- This header is the type contract for packed hardware tables. Field additions, order changes, or wrong comments about chip-specific fields can break serializers and callers.
- Several structs contain fields that exist only on some chip families; callers must use the correct table ops array or the wrong fields will be ignored or packed incorrectly.
- Maximum counts differ between SJA1105 and SJA1110 families, making generic callers vulnerable to off-by-family capacity assumptions.
- The public fallback between static and dynamic table indices includes fake dynamic-only indices; code must not use them as static table indexes.

## Test/Build Signals

- Build signal: all driver files including this header must agree on struct names, prototypes, and exported table op arrays.
- Configuration signal: valid setup paths should allocate/populate only tables whose `BLK_IDX_*` operations are present for the selected chip.
- Runtime signal: successful static config reloads indicate that sizes, block IDs, and packing callbacks match the hardware.
- Regression signal: enabling optional TAS/VL/CBS/SJA1110 paths exercises many of the chip-specific declarations in this header.

