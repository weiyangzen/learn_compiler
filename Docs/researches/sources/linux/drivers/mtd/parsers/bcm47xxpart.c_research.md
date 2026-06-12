# Research: sources/linux/drivers/mtd/parsers/bcm47xxpart.c

## Purpose
`bcm47xxpart.c` is an MTD partition parser for Broadcom BCM47XX flash layouts. It scans erase-block-aligned flash regions for known bootloader, firmware, filesystem, board data, and NVRAM signatures, then exposes the discovered regions as Linux MTD partitions.

## Important APIs/Data Structures
- `struct trx_header` models the TRX firmware header fields used to detect firmware length and subpartition offsets.
- `bcm47xxpart_parse()` is the parser callback registered through `module_mtd_part_parser()`.
- `bcm47xxpart_add_part()` fills `struct mtd_partition` entries with a name, offset, and mask flags.
- `bcm47xxpart_bootpartition()` reads the CFE NVRAM `bootpartition` variable through `bcm47xx_nvram_getenv()`.
- Constants such as `CFE_MAGIC`, `TRX_MAGIC`, `NVRAM_HEADER`, `BOARD_DATA_MAGIC`, `SQUASHFS_MAGIC`, and `SHSQ_MAGIC` define the on-flash signatures.

## Control Flow
The parser allocates a fixed-size partition array and a temporary read buffer, normalizes erase block size to at least 4 KiB, and scans flash block by block. Each block is read with `mtd_read()` and compared against signatures in priority order: boot/CFE, board data, factory/POT/ML regions, TRX firmware, squashfs rootfs, middle-block NVRAM, and a secondary board-data signature at mid-block.

TRX partitions are recorded as `firmware` and skipped according to the maximum of TRX length and subpartition offsets rounded to the block size. After the scan, the parser separately checks common trailing NVRAM sizes at the end of flash. Partition sizes are inferred from the next discovered partition or the end of the device. Finally, detected TRX entries are renamed according to `bootpartition`: the active TRX keeps `firmware` with `types = { "trx" }`, while others become `failsafe`.

## Dependencies
This file depends on the MTD core partition parser API, `mtd_read()`, kernel allocation helpers, UAPI magic definitions, and Broadcom NVRAM access. It conditionally limits BCM47XX MIPS scanning above 32 MiB when `CONFIG_BCM47XX` is enabled.

## Integration Points
The parser is selected by the compatible string `brcm,bcm947xx-cfe-partitions` and registers under the parser name `bcm47xxpart`. Its TRX handoff uses `types = trx_types`, causing nested TRX parsing by the `trx` parser where applicable. It also interacts with bootloader policy through the `bootpartition` NVRAM value.

## Risks
Partition size inference depends on monotonically discovered offsets; unusual layouts or false-positive magic values can create misleading partitions. The fixed maximum of 20 partitions stops scanning on larger layouts. TRX length fields are known to be unreliable, so the heuristic may skip too much or too little if TRX offsets are malformed. Non-bitflip read errors are logged and skipped, which can hide damaged flash regions from the resulting map.

## Test/Build Signals
Build coverage requires the parser object to compile with MTD partition support and Broadcom NVRAM headers available. Runtime test signals include successful detection of boot, firmware, backup/failsafe, rootfs, board_data, and nvram partitions on representative BCM47XX NOR/NAND images, plus nested TRX parser invocation for the active firmware partition.
