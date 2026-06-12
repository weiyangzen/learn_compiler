# Research: sources/linux/drivers/mtd/nand/spi/otp.c

## Purpose

This file implements generic SPI-NAND OTP support for the MTD OTP API. It translates factory/user OTP layouts supplied by manufacturer tables into MTD info, read, write, erase, and lock callbacks.

## Important APIs/Data Structures

- `spinand_otp_page_size()`, `spinand_fact_otp_size()`, and `spinand_user_otp_size()` compute OTP capacity from NAND geometry and layout metadata.
- `spinand_otp_check_bounds()` and `spinand_user_otp_check_bounds()` enforce valid offsets and lengths.
- `spinand_otp_rw()` performs page-based OTP read/write loops through `spinand_read_page()` and `spinand_write_page()`.
- `spinand_fact_otp_read()`, `spinand_user_otp_read()`, and `spinand_user_otp_write()` are exported SPI-NAND-level helpers.
- `spinand_mtd_*_otp_*()` functions adapt SPI-NAND OTP operations to `struct mtd_info` callbacks.
- `spinand_set_mtd_otp_ops()` installs MTD OTP callbacks when layouts are present.

## Control Flow

Manufacturer tables provide factory and/or user OTP layouts and optional info/lock callbacks. During SPI-NAND initialization, `core.c` calls `spinand_set_mtd_otp_ops()` if either OTP area is non-empty. MTD OTP reads and writes lock `spinand->lock`, validate bounds, enable the OTP configuration state as needed through the lower-level helpers, iterate page I/O, update returned lengths, and then return through the MTD API. Erase and lock paths validate user OTP bounds and call manufacturer hooks where available.

## Dependencies

The file depends on the SPI-NAND core read/write page helpers, NAND geometry helpers, MTD OTP callback fields, mutex protection in `struct spinand_device`, and manufacturer-provided `spinand_fact_otp_ops`/`spinand_user_otp_ops`.

## Integration Points

This is the bridge between vendor OTP descriptions in files such as `esmt.c` and `micron.c` and user-visible MTD OTP operations. It is linked into `spinand.o` and called from `core.c` after chip detection and before final MTD registration.

## Risks

OTP areas can be one-time programmable or permanently lockable, so bounds and lock handling are high risk. Page-based copying must correctly handle unaligned offsets and short lengths. Manufacturer callbacks may have device-specific assumptions about page numbering or lock granularity; generic code must preserve the layout's `start_page`/`npages` contract.

## Test/Build Signals

Build signal is successful `otp.o` linkage with `core.o`. Runtime signals include correct `get_fact_prot_info`/`get_user_prot_info` results, bounded read/write lengths, refusal of invalid offsets, user OTP erase semantics matching all-`0xff` programming behavior, and lock calls affecting only the requested valid OTP area.
