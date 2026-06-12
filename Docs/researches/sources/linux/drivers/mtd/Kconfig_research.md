# Research: sources/linux/drivers/mtd/Kconfig

## Purpose

`drivers/mtd/Kconfig` is the top-level configuration menu for Memory Technology Device support. It introduces the `MTD` menuconfig symbol, defines common MTD user modules and translation layers, and includes the Kconfig trees for parsers, chip drivers, maps, devices, NAND, LPDDR, SPI NOR, UBI, and HyperBus.

The file is declarative rather than executable, but it controls which MTD subsystems are visible, buildable, and selected by dependent features.

## Important APIs and Data Structures

- `menuconfig MTD` is the root tristate. It implies `NVMEM` and gates the remainder of the file with `if MTD`.
- `MTD_TESTS` enables dangerous test modules, restricted to module builds through `depends on m`.
- `MTD_BLKDEVS` is an internal tristate selected by block-like MTD users.
- User-facing translation/block symbols include `MTD_BLOCK`, `MTD_BLOCK_RO`, `FTL`, `NFTL`, `NFTL_RW`, `INFTL`, `RFD_FTL`, `SSFDC`, `SM_FTL`, `MTD_OOPS`, `MTD_PSTORE`, and `MTD_SWAP`.
- Partition and topology symbols include `MTD_PARTITIONED_MASTER` and `MTD_VIRT_CONCAT`.
- `source` statements integrate child Kconfig menus under `drivers/mtd/parsers`, `chips`, `maps`, `devices`, `nand`, `lpddr`, `spi-nor`, `ubi`, and `hyperbus`.

## Control Flow

Configuration starts with the root `MTD` tristate. When disabled, all nested choices and source files are skipped. When enabled, the file first exposes tests, partition parsers, and user modules/translation layers. It then defines options that influence master/partition behavior and virtual concatenation before including hardware and subsystem-specific Kconfig files.

Several symbols select shared infrastructure. Block-style users select `MTD_BLKDEVS`; `SM_FTL` also selects NAND core and software Hamming ECC support. `MTD_PSTORE` depends on `PSTORE_BLK`, and `MTD_SWAP` depends on swap support.

## Dependencies

This Kconfig depends on the broader kernel Kconfig language and symbols from block, swap, pstore, NAND, and other subsystems. Child Kconfig files depend on `MTD` being active and further refine hardware-specific choices.

## Integration Points

- The top-level kernel configuration includes this file through the driver Kconfig hierarchy.
- `drivers/mtd/Makefile` consumes the symbols defined here to decide which objects and subdirectories to build.
- Child Kconfig files, especially `drivers/mtd/chips/Kconfig`, define hardware-specific symbols used by chip driver Makefiles.
- Filesystems, block translation layers, pstore, swap, and UBI integrate through selected MTD user modules.

## Risks

- `MTD_TESTS` is explicitly dangerous because tests can erase full devices; enabling it in production configurations can destroy data.
- Translation layers such as FTL/NFTL include patent and hardware-scope warnings; enabling them outside intended devices may be legally or operationally risky.
- `MTD_BLOCK` warns that emulating small block operations on flash can be unsafe because erase blocks are large.
- `MTD_PARTITIONED_MASTER` changes historical master/partition visibility semantics and can expose overlapping data through multiple devices.
- `MTD_VIRT_CONCAT` depends on retained masters and creates logical devices spanning physical chips, so partitioning and erase-boundary assumptions need care.

## Test and Build Signals

- Kconfig smoke tests should verify `MTD=n` hides nested menus and `MTD=y/m` exposes child source menus.
- Build tests should cover representative configs: core-only MTD, block users, pstore/oops, translation layers, and chip/map combinations.
- Runtime validation depends on selected child drivers, but top-level signals include presence of MTD character/block devices and expected module availability.
