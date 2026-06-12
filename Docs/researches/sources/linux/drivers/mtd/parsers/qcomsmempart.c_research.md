# Research: sources/linux/drivers/mtd/parsers/qcomsmempart.c

## Purpose
`qcomsmempart.c` parses Qualcomm flash partition tables stored in SMEM and converts them into MTD partitions.

## Important APIs/Data Structures
- `struct smem_flash_pentry` describes one SMEM partition entry with name, block offset, block length, and attributes.
- `struct smem_flash_ptable` describes the SMEM partition table header and entry array.
- `parse_qcomsmem_part()` validates and converts the table.
- `parse_qcomsmem_cleanup()` frees dynamically duplicated partition names.

## Control Flow
The parser rejects NOR flash when 4 KiB SPI NOR sectors are enabled, because the SMEM layout assumes erase-block units incompatible with that mode. It first reads the SMEM table header with `qcom_smem_get()`, validates both magic values, checks the partition count, determines full table length from version 3 or 4, and reads the complete table. It counts non-empty names, allocates an MTD partition array, lowercases each duplicated name, converts block offsets and lengths by multiplying by `mtd->erasesize`, copies the raw attribute byte into `mask_flags`, and returns the partition count.

## Dependencies
The file depends on Qualcomm SMEM APIs, MTD partition parser interfaces, ctype lowercasing, endian conversion, and dynamic allocation.

## Integration Points
It registers parser `qcomsmem` for compatible `qcom,smem-part`. Cleanup is supplied because partition names are allocated per entry. The parser is typically used by Qualcomm NAND/NOR platforms whose boot firmware publishes the flash table in SMEM.

## Risks
The code maps `attr` directly to `mask_flags`, so table attribute semantics must match MTD mask flags. Names are copied with `kstrdup()` from a fixed 16-byte field; if firmware does not null-terminate a full-length name, copying can read beyond the field. Partition count validation allows up to v4 maximum before version-specific length validation, but v3 tables with more than 16 entries depend on firmware consistency.

## Test/Build Signals
Tests should cover v3 and v4 tables, empty entries, uppercase names, invalid magic, unsupported version, `-EPROBE_DEFER` from SMEM, and the SPI NOR 4 KiB-sector rejection. Build signals include availability of `linux/soc/qcom/smem.h` and parser cleanup registration.
