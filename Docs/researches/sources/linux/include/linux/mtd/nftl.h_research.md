# Research: sources/linux/include/linux/mtd/nftl.h

## Purpose
Defines the in-kernel NAND Flash Translation Layer record and helper prototypes for legacy NFTL block devices.

## Important APIs/data structures
`struct NFTLrecord` embeds `struct mtd_blktrans_dev`, media header pointer, geometry, erase-unit counts/ranges, last-free tracking, erase instruction, and EUN/VUN mapping tables. Macros define special block markers, major number, maximum devices, sectors per unit, and partition bits. APIs mount, format blocks, and read/write OOB metadata.

Local declaration scan: 9 macros, 4 struct declarations, 0 enum declarations. Notable declarations include structs `NFTLrecord`, `mtd_blktrans_dev`, `NFTLMediaHeader`, `erase_info`.

## Control flow
NFTL mounting reads media headers and builds EUN/VUN chains. Logical block requests traverse translation tables to physical erase units, allocate or format units as needed, and access metadata via OOB helpers.

## Dependencies
Includes MTD core, blktrans, and user-visible NFTL layout definitions from `mtd/nftl-user.h`, and is kernel-only. Direct include scan: `<linux/mtd/mtd.h>`, `<linux/mtd/blktrans.h>`, `<mtd/nftl-user.h>`.

## Integration points
Hooks NAND MTD devices into the MTD block translation layer under the legacy NFTL format and major number.

## Risks
Translation-table corruption can redirect data. OOB metadata interpretation depends on NAND layout. The legacy constants and small counters may not suit large modern NAND without careful bounds checks.

## Test/build signals
Build signals include NFTL and blktrans configurations. Runtime signals include mounting known NFTL media, OOB metadata round-trips, correct logical-to-physical mapping, and block-device I/O tests.
