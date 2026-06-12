# Research: sources/linux/drivers/mtd/nand/spi/core.c

## Purpose

This file is the generic SPI-NAND framework. It detects SPI-NAND chips, selects SPI MEM operation variants, configures bus modes and on-die ECC, implements MTD read/write/erase/bad-block operations, handles direct mappings and continuous reads, and registers the device as an MTD NAND device.

## Important APIs/Data Structures

- `struct spinand_device`, `struct nand_device`, `struct mtd_info`, `struct spi_mem_op`, and `struct nand_page_io_req` are the central objects.
- Operation fillers such as `spinand_fill_get_feature_op()`, `spinand_fill_prog_exec_op()`, and `spinand_fill_wr_en_op()` instantiate command templates.
- Register helpers `spinand_read_reg_op()`, `spinand_write_reg_op()`, `spinand_upd_cfg()`, and `spinand_select_target()` manage status/configuration and multi-die selection.
- `spinand_ondie_ecc_engine_ops` implements the NAND ECC engine callbacks for on-die ECC.
- MTD entry points include `spinand_mtd_read()`, `spinand_mtd_write()`, `spinand_mtd_erase()`, `spinand_mtd_block_isbad()`, `spinand_mtd_block_markbad()`, suspend, and resume.
- `spinand_manufacturers[]` is the detector's manufacturer table.

## Control Flow

`spinand_probe()` allocates the device, binds it to `spi_mem`, initializes the lock and MTD parent, then calls `spinand_init()`. Initialization allocates DMA-safe scratch/data buffers, sets default SSDR command templates, resets the chip, runs ID detection, initializes manufacturer metadata, reads and caches configuration registers, configures the chip, unlocks blocks, initializes the NAND device and ECC engine, sets MTD callbacks, installs OTP callbacks when present, creates SPI MEM direct maps, and returns to probe for `mtd_device_register()`. Reads iterate over NAND pages, select the target, prepare ECC, issue page read, wait for ready, read cache through dirmap, save ECC status, and finish ECC accounting. Writes enable writes, fill cache, execute program, wait, and check program-fail bits. Erases enable writes, execute block erase, wait, and check erase-fail bits.

## Dependencies

The file depends on the SPI MEM API, SPI core, NAND core, MTD core, MTD OOB layout helpers, module infrastructure, OF matching, and manufacturer descriptors from the sibling vendor files. OTP integration depends on `otp.c` via `spinand_set_mtd_otp_ops()`.

## Integration Points

It registers a `spi_mem_driver` named `spi-nand` with SPI and OF IDs. It integrates with manufacturer files through `spinand_match_and_init()`, with the NAND core through `nanddev_init()` and `nand_ops`, with MTD through function pointers and `mtd_device_register()`, and with SPI controllers through `spi_mem_exec_op()`, `spi_mem_dirmap_create()`, and dirmap read/write calls.

## Risks

Operation selection is controller-dependent; wrong variant filtering can reject valid chips or choose unsupported bus modes. Continuous read has strict controller chip-select behavior and falls back only after detecting broken partial dirmap progress. ECC status handling combines generic and vendor-specific semantics, so bad callbacks affect data integrity reporting. Buffer sizing uses eraseblock-sized `databuf` with OOB placed after one page; changes must preserve DMA-safe alignment and page/OOB offsets. Suspend/resume temporarily switches ODTR devices back to SSDR, so vendor `configure_chip()` paths must remain symmetric.

## Test/Build Signals

Build signals include successful linkage with all manufacturer descriptors and OTP helpers under `CONFIG_MTD_SPI_NAND`. Runtime signals are chip ID detection, operation variant selection, direct-map creation, MTD registration, correct ECC strength/step-size exposure, successful read/write/erase/bad-block operations, OTP ioctl behavior when supported, and suspend/resume returning the chip to usable mode.
