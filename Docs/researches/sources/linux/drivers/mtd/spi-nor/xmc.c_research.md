# Research: sources/linux/drivers/mtd/spi-nor/xmc.c

## Purpose
This file registers the XMC SPI NOR manufacturer with two XM25QH parts. It is a simple manufacturer table with no custom fixups.

## Important APIs/data structures
The exported object is `spi_nor_xmc`. `xmc_nor_parts` contains `XM25QH64A` and `XM25QH128A` entries with JEDEC IDs, sizes, 4 KiB sector support, and dual/quad read flags for non-SFDP capability fallback.

## Control flow
The SPI NOR core matches a JEDEC ID against the table and uses the static flags if needed. There are no runtime callbacks or late initialization paths in this file.

## Dependencies
The file depends only on SPI NOR public definitions and `core.h` table macros.

## Integration points
The manufacturer object is consumed by the SPI NOR manufacturer registry. The parts table supplies capacity and read/erase capabilities to generic SPI NOR probe and MTD registration.

## Risks
Because no fixups are present, any XMC-specific SFDP or mode quirks must be handled generically or by future table updates. Incorrect static size or flags would directly expose wrong MTD geometry.

## Test/build signals
Build success is the main static signal. Runtime validation is JEDEC probe success and expected MTD size/capabilities for `XM25QH64A` and `XM25QH128A`.
