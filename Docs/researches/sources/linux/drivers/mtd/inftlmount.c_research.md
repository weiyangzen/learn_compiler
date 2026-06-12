# Research: sources/linux/drivers/mtd/inftlmount.c

## Purpose
`inftlmount.c` discovers and validates an INFTL-formatted NAND medium. It reads the media header, allocates physical and virtual unit tables, reconstructs virtual unit chains from OOB metadata, formats invalid or unreferenced erase units, and supplies formatting/debug helpers used by `inftlcore.c`.

## Important APIs/Data Structures
The main exported routines are `INFTL_mount()`, `INFTL_formatblock()`, `INFTL_dumptables()`, and `INFTL_dumpVUchains()`. It uses `struct INFTLrecord`, `struct INFTLMediaHeader`, `struct INFTLPartition`, `struct inftl_unithead1`, and `struct inftl_unittail`. `PUtable` stores physical-unit state and chain links; `VUtable` maps logical virtual units to the newest physical erase unit.

## Control Flow
`find_boot_record()` scans erase units for the `BNAND` media header, verifies the spare header, converts little-endian fields, selects the first BDTL partition, computes erase-unit geometry, allocates tables, marks boot/media/bad units reserved, and returns the media unit. `INFTL_mount()` then runs three passes: explore units and build chains, validate chains using ANAC sequence information and break loops, then format unreferenced blocks and count free units. `INFTL_formatblock()` erases each physical eraseblock inside an INFTL erase unit, verifies data/OOB are all `0xff`, writes an erase mark, and marks bad blocks on failure.

## Dependencies
The file depends on MTD erase/read/OOB APIs and the INFTL OOB layout declared in `linux/mtd/inftl.h`. `inftl_read_oob()` and `inftl_write_oob()` are provided by `inftlcore.c`.

## Integration Points
`INFTL_mount()` is called during `inftl_add_mtd()` before the block device is registered. `INFTL_formatblock()` is reused by fold/delete paths in `inftlcore.c` when freeing erase units.

## Risks
Mount-time recovery formats invalid chains, so incorrect corruption detection can destroy recoverable data. The code tolerates some media-header ECC issues but requires primary and spare headers to match. Quick-mount metadata is explicitly unsupported and erased.

## Test/Build Signals
Build requires INFTL support with MTD. Runtime diagnostics include missing boot record, media-header sanity failures, invalid erase marks, infinite chains, and formatting warnings for unreferenced units.
