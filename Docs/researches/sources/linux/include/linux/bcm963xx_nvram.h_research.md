# Research: sources/linux/include/linux/bcm963xx_nvram.h

## Purpose
This header defines the Broadcom BCM963xx board NVRAM binary layout and helpers for interpreting NAND partition offsets and sizes stored in that layout.

## Important APIs/Data Structures
Important constants include `BCM963XX_NVRAM_V4_SIZE`, `BCM963XX_NVRAM_V5_SIZE`, and `BCM963XX_DEFAULT_PSI_SIZE`. `enum bcm963xx_nvram_nand_part` names boot, rootfs, data, and bad-block-table partitions. `struct bcm963xx_nvram` contains version, bootline, board name, PSI size, MAC base/count, checksums, reserved layout padding, and arrays for NAND partition offsets and sizes. Inline helpers convert partition fields from KiB units to bytes.

## Control Flow
Board code reads enough bytes for the required NVRAM version, validates checksums externally, then accesses fields directly or through the NAND partition macros.

## Dependencies
It depends on CRC, Ethernet address length, size constants, fixed-width types, and pure-function annotations.

## Integration Points
BCM963xx board setup, MTD partitioning, MAC address allocation, bootline handling, and CFE-derived configuration parsing integrate with this layout.

## Risks
Risks include using `sizeof(struct bcm963xx_nvram)` instead of version size constants, endian assumptions, stale checksums, and out-of-range enum indexing.

## Test/Build Signals
Tests should parse v4 and v5 samples, verify partition KiB-to-byte conversion, validate MAC count/base handling, and reject corrupt checksum data in consumers.
