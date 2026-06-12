# Research: sources/linux/drivers/mtd/parsers/parser_imagetag.c

## Purpose
`parser_imagetag.c` parses BCM963xx CFE image tags inside a firmware partition and splits the image into kernel and rootfs MTD partitions.

## Important APIs/Data Structures
- `struct bcm_tag` comes from the BCM963xx image tag header and stores ASCII addresses, lengths, board ID, tag version, and CRC.
- `bcm963xx_read_imagetag()` reads and validates the tag header CRC.
- `bcm963xx_parse_imagetag_partitions()` interprets tag fields and emits kernel/rootfs partitions.
- `STR_NULL_TERMINATE()` forces fixed-width tag strings to be null-terminated before numeric parsing.

## Control Flow
The parser allocates a tag buffer, reads the tag at offset zero, validates the header CRC, and parses `flash_image_start`, `kernel_address`, `kernel_length`, and `total_length`. Tag addresses are absolute flash addresses, so it computes a relative base offset by assuming either kernel or rootfs immediately follows the tag. It distinguishes the default Broadcom rootfs-first layout from OpenWrt kernel-first layout, computes rootfs and spare lengths, allocates partition entries, and orders kernel/rootfs according to their physical layout.

## Dependencies
The file depends on BCM963xx tag definitions, CRC32, MTD APIs, OF matching, allocation helpers, and vmalloc for the tag buffer.

## Integration Points
It registers parser `bcm963xx-imagetag` for compatible `brcm,bcm963xx-imagetag`. `bcm63xxpart.c` assigns this parser type to its outer `linux` partition, allowing nested firmware splitting.

## Risks
The code trusts decimal ASCII fields after CRC validation but only checks that kernel/rootfs addresses are above `BCM963XX_EXTENDED_SIZE`. Malformed total length or kernel length can produce incorrect spare/rootfs sizing. Spare space is folded into rootfs for kernel-first layouts but only logged for rootfs-first layouts, so layout interpretation is important for writable rootfs behavior.

## Test/Build Signals
Tests should cover valid Broadcom and OpenWrt layouts, invalid header CRC, non-null-terminated fixed strings, invalid numeric fields, zero kernel/rootfs lengths, and nested parsing from a `linux` partition. Build signals include OF match table and parser registration.
