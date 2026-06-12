# Research: sources/linux/drivers/mtd/parsers/ofpart_bcm4908.c

## Purpose
`ofpart_bcm4908.c` supplies a Broadcom BCM4908-specific post-processing quirk for fixed partitions parsed from device tree. It renames duplicated firmware slots according to the bootloader-provided active root filesystem offset.

## Important APIs/Data Structures
- `bcm4908_partitions_fw_offset()` scans root-node `brcm_blparms` strings for `NAND_RFS_OFS=<value>`.
- `bcm4908_partitions_post_parse()` is called after fixed partition parsing and mutates partition names.
- `BLPARAMS_FW_OFFSET` defines the bootloader parameter key.

## Control Flow
The helper locates the root device-tree node and iterates strings in `brcm_blparms`. If it finds `NAND_RFS_OFS=`, it parses the value with `kstrtoul()` and returns the offset shifted left by 10, converting KiB units to bytes. The post-parse hook iterates all parsed partitions and, for nodes compatible with `brcm,bcm4908-firmware`, names the partition at the active offset `firmware`; other firmware-compatible entries are named `backup`. If no bootloader offset is found, compatible entries are named `firmware`.

## Dependencies
This file depends on OF node traversal and string properties, MTD partition structures, and the fixed-partitions quirk hook declared in `ofpart_bcm4908.h`.

## Integration Points
`ofpart_core.c` attaches this hook to the `brcm,bcm4908-partitions` compatible when `CONFIG_MTD_OF_PARTS_BCM4908` is enabled. It integrates bootloader state into otherwise static device-tree partition names.

## Risks
The offset is interpreted as KiB and shifted without range checking against the MTD size. Missing or unparsable `brcm_blparms` falls back to naming all compatible entries `firmware` when `fw_offset < 0`, which can be ambiguous on dual-image layouts. The function mutates partition names after parsing, so later consumers should not rely solely on device-tree labels for these entries.

## Test/Build Signals
Build coverage requires `CONFIG_MTD_OF_PARTS_BCM4908` and `ofpart_core.c` integration. Runtime tests should include active-offset matches, offset mismatch between two firmware entries, missing `brcm_blparms`, and invalid numeric strings.
