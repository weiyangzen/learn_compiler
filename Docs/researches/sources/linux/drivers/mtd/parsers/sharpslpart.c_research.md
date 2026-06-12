# Research: sources/linux/drivers/mtd/parsers/sharpslpart.c

## Purpose
`sharpslpart.c` parses NAND partition tables used by Sharp SL-series devices whose partition metadata is stored through a Sharp-specific logical FTL mapping.

## Important APIs/Data Structures
- `struct sharpsl_ftl` stores a logical-to-physical block map.
- `sharpsl_nand_get_logical_num()` decodes redundant logical block numbers from OOB bytes.
- `sharpsl_nand_init_ftl()` scans physical blocks and builds the logical map.
- `struct sharpsl_nand_partinfo` stores start/end/magic entries for the three partitions.
- `sharpsl_parse_mtd_partitions()` is the MTD parser callback.

## Control Flow
The parser first verifies that OOB bytes 8 through 15 are free for the FTL metadata. It initializes a logical mapping over the first 7 MiB, skipping bad blocks and decoding OOB logical numbers with parity checks. It then tries to read the first partition table at logical address `0x00060000`; if validation fails, it retries the backup table at `0x00064000`. A valid table must contain BOOT, FSRO, and FSRW magic values and monotonically ordered ranges. The final output is three partitions named `smf`, `root`, and `home`.

## Dependencies
The file depends on MTD OOB layout APIs, bad-block checks, `mtd_read_oob()`, `mtd_read()`, bit operations, endian helpers, and MTD parser registration.

## Integration Points
It registers parser `sharpslpart` without an OF match table, so users must request it by parser name or platform parser list. The partition names match historical Sharp SL naming used by existing userspace and images.

## Risks
The parser assumes the Sharp FTL metadata lives in OOB bytes 8 to 15 and rejects devices whose OOB layout does not expose those bytes. Logical reads only support a single erase block at a time. The third partition end is forced to `master->size` to work around older 64 MiB hardcoded values, which may hide malformed metadata. Duplicate logical mappings keep the first physical block found.

## Test/Build Signals
Tests should cover OOB layout acceptance/rejection, primary and backup partition tables, bad block skips, invalid OOB parity, magic mismatch, range sanity failures, and corrected ECC bitflip reads. Build signals include parser registration and successful compilation with NAND OOB APIs.
