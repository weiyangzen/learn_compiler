# Research: sources/linux/include/linux/mtd/inftl.h

## Purpose
Defines the in-kernel Inverse NAND Flash Translation Layer record and helper prototypes for mounting, formatting, and OOB access.

## Important APIs/data structures
`struct INFTLrecord` embeds `struct mtd_blktrans_dev`, media header, geometry, erase-unit ranges, free-unit tracking, physical/virtual unit tables, erase instruction, and block counts. APIs include `INFTL_mount()`, `INFTL_formatblock()`, table dump helpers, and `inftl_read_oob()`/`inftl_write_oob()`.

Local declaration scan: 3 macros, 4 struct declarations, 0 enum declarations. Notable declarations include structs `INFTLrecord`, `mtd_blktrans_dev`, `INFTLMediaHeader`, `erase_info`.

## Control flow
INFTL setup mounts media by reading headers and building PU/VU tables, translates logical sectors to virtual units and physical erase units, uses OOB helpers for metadata, and formats blocks when recycling or initializing units.

## Dependencies
Includes `linux/mtd/blktrans.h`, `linux/mtd/mtd.h`, `linux/mtd/nftl.h`, and user-visible INFTL media definitions from `mtd/inftl-user.h`. It is kernel-only and errors out outside `__KERNEL__`. Direct include scan: `<linux/mtd/blktrans.h>`, `<linux/mtd/mtd.h>`, `<linux/mtd/nftl.h>`, `<mtd/inftl-user.h>`.

## Integration points
Hooks NAND-backed MTD devices into the block translation layer so INFTL volumes appear as block devices under major `INFTL_MAJOR` with partition bits defined by `INFTL_PARTN_BITS`.

## Risks
PU/VU table corruption can misdirect sector I/O. OOB layout assumptions must match the underlying NAND driver. Geometry fields are small legacy types and must be validated against modern device sizes.

## Test/build signals
Compile signals include INFTL and blktrans builds. Runtime signals include successful INFTL mount, table dumps matching media, OOB metadata reads/writes, and block-device I/O over known INFTL images.
