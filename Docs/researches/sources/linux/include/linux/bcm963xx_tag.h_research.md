# Research: sources/linux/include/linux/bcm963xx_tag.h

## Purpose
This header defines the Broadcom BCM963xx firmware image tag layout used to describe board identity, image lengths, load addresses, flash layout, sequence, and CRCs.

## Important APIs/Data Structures
Constants specify fixed field widths such as `TAGVER_LEN`, `BOARDID_LEN`, `IMAGE_LEN`, `ADDRESS_LEN`, and CRC seed `IMAGETAG_CRC_START`. `PIRELLI_BOARDS` identifies special board names. `BCM963XX_EXTENDED_SIZE` defines the extended flash address offset. `struct bcm_tag` is the packed-on-disk style image header with string fields and CRC words for image, rootfs, kernel, and header.

## Control Flow
Firmware or image parsing code reads the tag, interprets string-encoded lengths/addresses, accounts for Broadcom rootfs/kernel layout conventions, subtracts extended address offsets where needed, and validates CRC fields.

## Dependencies
It depends on Linux types for fixed-width CRC fields.

## Integration Points
MTD image parsers, firmware upgrade tooling in kernel-adjacent code, OpenWrt-derived board support, and BCM963xx flash partition logic consume this layout.

## Risks
Risks include fixed-width string truncation, endian confusion for CRC fields, vendor-specific alternate information fields, Pirelli exceptions, and mismatched kernel/rootfs length interpretation.

## Test/Build Signals
Tests should parse known tags, verify CRC coverage, handle extended addresses, recognize Pirelli boards, and confirm structure field offsets remain stable.
