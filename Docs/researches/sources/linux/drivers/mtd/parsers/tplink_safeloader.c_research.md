# Research: sources/linux/drivers/mtd/parsers/tplink_safeloader.c

## Purpose
`tplink_safeloader.c` parses TP-Link Safeloader textual partition tables embedded in flash and returns the listed partitions as MTD partitions.

## Important APIs/Data Structures
- `struct safeloader_cmn_header` contains the big-endian size of the textual table.
- `mtd_parser_tplink_safeloader_read_table()` locates and reads the table using a device-tree offset.
- `mtd_parser_tplink_safeloader_parse()` parses textual `partition <name> base <offset> size <size>` lines.
- `mtd_parser_tplink_safeloader_cleanup()` frees duplicated names and the partition array.

## Control Flow
The table reader gets either the MTD partition OF node or the master node's `partitions` child, reads `partitions-table-offset`, reads the common header, allocates a null-terminated table buffer, and reads the table contents. The parser allocates up to 32 partitions, then starts at offset 4 inside the text buffer and repeatedly uses `sscanf()` with `%zn` to extract name, base, and size. Each name is duplicated. Parsing stops on the first nonmatching line or the maximum count.

## Dependencies
The file depends on MTD read APIs, OF property access, endian conversion, allocation helpers, and parser cleanup support.

## Integration Points
It registers parser `tplink-safeloader` for compatible `tplink,safeloader-partitions`. Device tree supplies the table offset; the on-flash Safeloader table supplies the actual partition entries.

## Risks
The table size from flash is trusted for allocation and read length. The parser assumes a specific text format and starts at a hardcoded data offset of 4 bytes. It does not validate that parsed partition ranges fit inside the MTD device. If no table node exists, `of_property_read_u32()` receives a null node path indirectly through the OF helper behavior, so DTS structure matters.

## Test/Build Signals
Tests should include valid tables, malformed lines, maximum 32 entries, bad table offsets, bitflip-tolerant reads, oversize table length, and cleanup after name allocation failures. Build signals include OF match table and cleanup callback registration.
