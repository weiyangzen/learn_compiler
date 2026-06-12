# Research: sources/linux/drivers/mtd/parsers/afs.c

## Purpose

This file implements the ARM Firmware Suite MTD partition parser. It scans erase blocks for AFS v1 and v2 footers, validates metadata/checksums, and returns MTD partition descriptors for firmware images.

## Important APIs/Data Structures

- `struct footer_v1` and `struct image_info_v1` model AFS v1 footer and image metadata.
- `word_sum()` and `word_sum_v2()` implement v1 and v2 checksum helpers.
- `afs_is_v1()` and `afs_is_v2()` detect footer magic at erase-block ends.
- `afs_parse_v1_partition()` and `afs_parse_v2_partition()` convert footer/image metadata into `struct mtd_partition`.
- `parse_afs_partitions()` is the parser entry point.
- `afs_parser` registers the parser name `afs` with OF compatible `arm,arm-firmware-suite`.

## Control Flow

The parser first scans all erase blocks to count v1/v2 footers, allocates a partition array, then scans again to parse each matching block. V1 parsing reads the footer, verifies the checksum, skips SIB records, reads image-info metadata, validates name termination, and creates a partition at the image start with eraseblock-rounded size. V2 parsing reads the footer and image information, validates checksum with 32-bit or 64-bit padding assumptions, extracts region metadata, and creates a partition for the described region. Errors free allocated partition names and return failure.

## Dependencies

The file depends on MTD read APIs, MTD partition structures, OF parser matching, kernel allocation/string helpers, and module MTD parser registration. It uses eraseblock size and total MTD size to bound offsets.

## Integration Points

The parser is built when `CONFIG_MTD_AFS_PARTS` selects `afs.o`. It registers through `module_mtd_part_parser(afs_parser)` and can be selected by parser name or device-tree compatible string during MTD device registration.

## Risks

V1 address masking assumes flash size is a power-of-two-style mask and can mis-handle unusual sizes. V2 parsing iterates regions but writes into a single `part` slot, so multi-region images require careful interpretation. Name allocation must be freed on parser failure. Checksum or footer false positives could create incorrect partitions over arbitrary flash contents.

## Test/Build Signals

Build signal is successful `afs.o` compilation under `CONFIG_MTD_AFS_PARTS`. Runtime signals include detecting v1/v2 footer magic, rejecting bad checksums, skipping v1 SIB entries, creating partitions with expected names/offsets/sizes, and clean failure with no leaked names when metadata reads fail.
