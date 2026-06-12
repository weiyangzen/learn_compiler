# Research: sources/linux/drivers/mtd/inftlcore.c

## Purpose
`inftlcore.c` is the block translation core for INFTL, the Inverse Flash Translation Layer used on M-Systems DiskOnChip NAND devices. It registers an `mtd_blktrans_ops` backend named `inftl`, mounts only suitable DiskOnChip NAND MTD devices, and translates 512-byte logical sectors into erase-unit chains maintained in flash OOB metadata.

## Important APIs/Data Structures
The central structure is `struct INFTLrecord`, treated as an embedded `struct mtd_blktrans_dev` and backed by `PUtable` and `VUtable`. Public helpers `inftl_read_oob()` and `inftl_write_oob()` wrap `mtd_read_oob()`/`mtd_write_oob()` using `MTD_OPS_PLACE_OOB`. Internal helpers include `INFTL_findfreeblock()`, `INFTL_foldchain()`, `INFTL_makefreeblock()`, `INFTL_findwriteunit()`, `INFTL_deleteblock()`, `inftl_readblock()`, and `inftl_writeblock()`.

## Control Flow
`module_mtd_blktrans(inftl_tr)` registers callbacks. `inftl_add_mtd()` filters NAND DiskOnChip devices, allocates an INFTL record, calls `INFTL_mount()`, computes CHS geometry, and registers the block translation device. Reads walk the virtual unit chain until a used or deleted sector marker is found; missing sectors read as zero. Writes allocate or reuse an erase unit, emit sector data plus OOB status, or delete the sector when the buffer is all zero. When free units run low, the longest chain is folded by copying live sectors into the newest unit and erasing older units.

## Dependencies
This file depends on MTD core, NAND bad-block support, `linux/mtd/nftl.h`, `linux/mtd/inftl.h`, and mount/format routines implemented in `inftlmount.c`.

## Integration Points
The block layer sees the driver through `mtd_blktrans_ops` methods `.readsect`, `.writesect`, `.getgeo`, `.add_mtd`, and `.remove_dev`. MTD integration uses OOB metadata and eraseblock status conventions shared with INFTL mount code.

## Risks
Chain walking has explicit loop guards, but metadata corruption can still cause data loss or forced formatting. Folding has power-failure exposure and comments acknowledge limited wear leveling. OOB status interpretation is fragile because sector validity depends on paired status bytes.

## Test/Build Signals
Build coverage comes from enabling INFTL support with MTD NAND DiskOnChip support. Runtime signals are kernel warnings for bad geometry, no free blocks, infinite chains, OOB read errors, and fold/delete failures.
