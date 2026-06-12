# Research: sources/linux/include/linux/mtd/platnand.h

## Purpose
Defines legacy platform data structures for board-specific raw NAND chips and controllers.

## Important APIs/data structures
`struct platform_nand_chip` stores chip count, chip offset, chip delay, options, BBT options, partition table/count, optional ECC setup, and partition parser types. `struct platform_nand_ctrl` supplies callbacks for probing/removing the controller, selecting a chip, and issuing hardware control. `struct platform_nand_data` groups chip and controller data.

Local declaration scan: 1 macros, 6 struct declarations, 0 enum declarations. Notable declarations include structs `platform_nand_chip`, `mtd_partition`, `platform_nand_ctrl`, `platform_nand_data`, `platform_nand_chip`, `platform_nand_ctrl`.

## Control flow
A platform NAND driver receives these structures, probes controller resources, applies chip options/ECC setup, uses control callbacks for command/address/CE signaling, scans NAND chips, and registers partitions.

## Dependencies
Includes `linux/mtd/rawnand.h`, so it depends on raw NAND core types and option flags. Direct include scan: `<linux/mtd/partitions.h>`, `<linux/mtd/rawnand.h>`, `<linux/platform_device.h>`.

## Integration points
Legacy board-file interface for raw NAND devices without full devicetree description or self-contained controller drivers.

## Risks
Callback ownership and chip-select behavior are board-specific. Bad options or ECC setup can make existing media unreadable. Partition parser type arrays must remain valid for probe lifetime.

## Test/build signals
Build signals are platform NAND users. Runtime signals include successful probe/remove callbacks, chip scan, ECC setup, and expected partition parser results.
