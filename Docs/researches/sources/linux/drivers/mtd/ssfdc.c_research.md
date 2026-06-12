# Research: sources/linux/drivers/mtd/ssfdc.c

## Purpose
This file implements a read-only SSFDC/SmartMedia Flash Translation Layer as an MTD block translation driver. It detects SSFDC-formatted small-page NAND, builds a logical-to-physical block map from OOB metadata, and exposes a read-only block device.

## Important APIs/data structures
`struct ssfdcr_record` embeds `struct mtd_blktrans_dev` and stores CHS geometry, CIS block, erase size, logical block map, and map length. `ssfdcr_tr` is the `mtd_blktrans_ops` registration. Helpers parse CIS signatures, OOB logical addresses, parity, CHS tables, and physical sector reads.

## Control flow
Module init registers the block translation driver. `ssfdcr_add_mtd()` filters for NAND with 16-byte OOB and bounded size, finds the CIS/IDI sector, initializes geometry, allocates the logical map, scans OOB addresses from physical blocks after the CIS block, then calls `add_mtd_blktrans_dev()`. Reads map a logical sector to a logical block, translate through `logic_block_map`, read the physical 512-byte sector, or return an erased `0xff` sector for unmapped blocks.

## Dependencies
The driver depends on MTD core reads, raw OOB reads, bad-block checks, and the MTD block translation framework. It also uses SmartMedia-specific OOB layout assumptions and the hard-coded CHS table.

## Integration points
The registered `ssfdc` block translator attaches to eligible MTD devices via `add_mtd` callbacks. It exposes geometry through `getgeo` and sectors through `readsect`, allowing legacy block consumers to read SSFDC media.

## Risks
The implementation is read-only and assumes small-page SmartMedia OOB conventions. The CIS probing loop appears to perform its CIS read when `mtd_block_isbad()` returns true, which is a fragile behavior to review against intended "first good block" semantics. Logical address parsing accepts only expected signature/parity fields; unexpected card formatting yields unmapped sectors.

## Test/build signals
Build coverage requires MTD block translation and raw NAND headers. Runtime success is detection log `Found ssfdc...`, valid CHS geometry, and successful logical sector reads. Failure signals include no device registration, OOB read failures, parity debug logs, or `-EIO` from physical sector reads.
