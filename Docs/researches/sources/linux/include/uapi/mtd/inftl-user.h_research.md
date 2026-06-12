# Research: sources/linux/include/uapi/mtd/inftl-user.h

## Purpose
Documents the legacy INFTL on-flash metadata format used by MTD translation layers for older NAND devices. It exposes media headers, partition descriptors, out-of-band unit control information, and partition type flags to user-space tools.

## Important APIs/Data Structures
- `OSAK_VERSION`, `PERCENTUSED`, and `SECTORSIZE` capture format constants expected by INFTL-aware tooling.
- `struct inftl_bci`, `inftl_unithead1`, `inftl_unithead2`, `inftl_unittail`, `union inftl_uci`, and `struct inftl_oob` describe OOB control metadata.
- `struct INFTLPartition` and `struct INFTLMediaHeader` describe partition table and media geometry fields.
- `INFTL_BINARY`, `INFTL_BDTL`, and `INFTL_LAST` classify partition records.

## Control Flow
- There is no executable control flow in this header; it is a binary layout contract for parsing or constructing INFTL metadata.
- Tools inspect the media header, walk the partition records until `INFTL_LAST`, then interpret OOB unit control information to understand block state.

## Dependencies
- Includes `<linux/types.h>` for fixed-width integer fields used in disk/OOB structures.

## Integration Points
- Integrates with MTD userspace utilities and legacy kernel INFTL handling that need identical on-flash structure definitions.
- The OOB structures are used alongside raw NAND OOB reads from the MTD ABI rather than through ioctls defined here.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- These structures describe persistent flash metadata; endian, padding, or size mistakes can make valid media appear corrupt.
- The format is legacy and hardware-specific, so modern tools should avoid rewriting metadata unless they fully understand the device layout.

## Test/Build Signals
- Build signal is successful inclusion by MTD utilities using fixed-width Linux UAPI types.
- Runtime confidence comes from parsing known INFTL images and matching expected partition counts, unit states, and erase-zone metadata.

