# Research: sources/linux/drivers/mtd/nftlmount.c

## Purpose

This file implements NFTL mount and consistency-recovery logic. It finds the NFTL media header, initializes erase-unit mapping tables, validates or repairs virtual unit chains, formats invalid/unreferenced blocks, and counts free erase units.

## Important APIs/Data Structures

- `find_boot_record()` locates primary and spare NFTL media headers and initializes core geometry/table state.
- `check_free_sectors()`, `check_and_mark_free_block()`, and `NFTL_formatblock()` validate and format erase units.
- `check_sectors_in_chain()`, `calc_chain_length()`, `format_chain()`, and `get_fold_mark()` handle chain consistency and interrupted fold detection.
- `NFTL_mount()` is the exported mount entry used by `nftlcore.c`.
- On-flash metadata structures include `NFTLMediaHeader`, `nftl_uci0`, `nftl_uci1`, `nftl_uci2`, and sector status values such as `SECTOR_FREE`, `SECTOR_USED`, and `SECTOR_IGNORE`.

## Control Flow

`NFTL_mount()` first calls `find_boot_record()`, which scans erase units for the `ANAND` header, checks media-header sanity, allocates `EUNtable`/`ReplUnitTable`, reserves boot/header/bad blocks, and stores formatted-size geometry. Mount then initializes `EUNtable`, scans unexplored blocks, follows replacement links from first blocks, validates logical block numbers and fold marks, formats invalid chains, resolves duplicate chains by keeping the longer chain, and checks sectors in chains with an in-progress fold mark. A second pass formats unreferenced blocks and counts free EUNs.

## Dependencies

The file depends on MTD read/erase/OOB helpers, bad-block APIs, NFTL metadata definitions, endian helpers, and `nftl_read_oob()`/`nftl_write_oob()` from `nftlcore.c`.

## Integration Points

`NFTL_mount()` is called by `nftl_add_mtd()` before blktrans device registration. `NFTL_formatblock()` is used both at mount time and later by `nftlcore.c` chain-folding code.

## Risks

Mount-time repair changes media by formatting blocks and writing erase marks, so false corruption detection can destroy recoverable data. Header discovery tolerates some ECC/header anomalies for legacy compatibility, which can also accept marginal media. Duplicate-chain resolution chooses the longer chain, a heuristic tied to interrupted folding. Several paths return `-1` rather than precise errno, limiting caller diagnostics.

## Test/Build Signals

Build signal is successful linkage with `nftlcore.o`. Runtime signals include finding the `ANAND` media header, sensible `nb_blocks`/`numvunits` values, populated mapping tables, free-block count initialization, and mount logs showing any formatted invalid chains or duplicate-chain recovery.
