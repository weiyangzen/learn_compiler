# Research: sources/linux/drivers/mtd/parsers/bcm63xxpart.c

## Purpose
`bcm63xxpart.c` parses Broadcom BCM63XX CFE NOR flash layouts. It creates the outer CFE, NVRAM, and Linux firmware partitions expected on CFE-booted BCM963xx systems.

## Important APIs/Data Structures
- `bcm63xx_detect_cfe()` checks the MIPS CFE entry seal when `CONFIG_MIPS` is enabled.
- `bcm63xx_read_nvram()` reads `struct bcm963xx_nvram`, validates it with `bcm963xx_nvram_checksum()`, and applies the default PSI size when missing.
- `bcm63xx_parse_cfe_nor_partitions()` constructs three `struct mtd_partition` entries.
- `bcm63xx_cfe_part_types` assigns the `bcm963xx-imagetag` nested parser to the `linux` partition.

## Control Flow
The top-level parser first verifies that the system appears to have booted from CFE. It allocates and reads the CFE NVRAM structure, then only accepts non-NAND devices. NOR parsing computes the CFE area as at least 64 KiB, rounds the NVRAM size to that erase size, and emits `CFE`, trailing `nvram`, and middle `linux` partitions.

## Dependencies
The file depends on BCM963xx NVRAM and image tag headers, the CRC helper used by the NVRAM checksum routine, MTD APIs, OF matching, and MIPS CFE boot information when built for MIPS.

## Integration Points
It registers as parser `bcm63xxpart` for `brcm,bcm963xx-cfe-nor-partitions`. The `linux` partition is explicitly typed as `bcm963xx-imagetag`, allowing `parser_imagetag.c` to split the firmware image into kernel and rootfs subpartitions.

## Risks
The parser refuses NAND and non-CFE boots, so boards with CFE-like flash but no detectable seal will not be parsed. A bad NVRAM checksum only warns, so corrupted `psi_size` content may still affect partition sizing. The allocation expression reserves extra bytes for names but the current code uses string literals, so the extra area is incidental rather than functional.

## Test/Build Signals
Useful build signals include `CONFIG_MIPS` and non-MIPS builds to verify the CFE detection path compiles both ways. Runtime tests should confirm three partitions with correct erase-size rounding, correct trailing NVRAM placement, and nested `bcm963xx-imagetag` parsing of the `linux` partition.
