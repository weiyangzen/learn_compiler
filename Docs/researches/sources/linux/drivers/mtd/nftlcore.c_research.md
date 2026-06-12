# Research: sources/linux/drivers/mtd/nftlcore.c

## Purpose

This file implements the legacy NAND Flash Translation Layer block-translation driver for M-Systems DiskOnChip devices. It mounts NFTL-formatted NAND through `NFTL_mount()`, exposes a block device via MTD blktrans, and implements read and optional write/fold behavior for virtual unit chains.

## Important APIs/Data Structures

- `struct NFTLrecord` is the main per-device object, embedding `mtd_blktrans_dev` and holding `EUNtable`, `ReplUnitTable`, geometry, media header, and free-block state.
- `nftl_add_mtd()` and `nftl_remove_dev()` integrate with the MTD blktrans framework.
- `nftl_read_oob()` and `nftl_write_oob()` wrap MTD OOB operations in `MTD_OPS_PLACE_OOB` mode.
- Under `CONFIG_NFTL_RW`, `NFTL_findfreeblock()`, `NFTL_foldchain()`, `NFTL_makefreeblock()`, `NFTL_findwriteunit()`, and `nftl_writeblock()` implement allocation, chain folding, and sector writes.
- `nftl_readblock()` resolves the latest valid sector in a virtual chain.
- `nftl_tr` registers the blktrans operations.

## Control Flow

When an MTD device is added, `nftl_add_mtd()` filters for NAND devices named `DiskOnChip`, allocates an `NFTLrecord`, calls `NFTL_mount()`, calculates CHS geometry, and registers the blktrans device. Reads compute the virtual unit chain from the block number, walk the replacement chain while inspecting OOB sector status, remember the last `SECTOR_USED` EUN, and read 512 bytes from that EUN or return zeroes if absent. Optional writes find or create a writable EUN, write data plus OOB status, and fold chains when free blocks are scarce.

## Dependencies

The file depends on MTD core/OOB APIs, raw NAND type checks, the MTD blktrans framework, NFTL on-flash metadata structures from `<linux/mtd/nftl.h>`, and `NFTL_mount()`/`NFTL_formatblock()` implemented in `nftlmount.c`.

## Integration Points

It registers as blktrans driver `nftl` with major `NFTL_MAJOR`, exposing read sectors and optional write sectors. It consumes DiskOnChip MTD devices and hands all low-level flash access to MTD read, write, erase, block-isbad, and OOB helpers.

## Risks

This is legacy translation-layer code with complex crash-recovery assumptions. Chain folding has windows where duplicate chains exist and relies on mount-time repair. Infinite-loop guards protect corrupt replacement chains but do not reconstruct all possible damage. `CONFIG_NFTL_RW` write support increases risk by modifying OOB metadata and erase-unit links. Geometry calculation is compatibility-oriented and may not exactly match all media sizes.

## Test/Build Signals

Build signals are successful compilation with and without `CONFIG_NFTL_RW`, and registration through `module_mtd_blktrans(nftl_tr)`. Runtime signals include only DiskOnChip NAND devices being claimed, successful mount, expected block-device size, readable sectors, correct all-zero output for unmapped sectors, and write/fold tests on disposable media when RW is enabled.
