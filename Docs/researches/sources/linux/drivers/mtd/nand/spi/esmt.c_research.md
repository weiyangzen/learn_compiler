# Research: sources/linux/drivers/mtd/nand/spi/esmt.c

## Purpose

This file adds ESMT SPI-NAND support. It contains two manufacturer descriptors for different ESMT IDs, multiple chip table entries, a shared OOB layout, and OTP metadata/locking callbacks for selected parts.

## Important APIs/Data Structures

- `read_cache_variants`, `write_cache_variants`, and `update_cache_variants` define common cache operations.
- `f50l1g41lb_ooblayout` maps OOB ECC and free regions.
- `f50l1g41lb_otp_info()`, `f50l1g41lb_fact_otp_info()`, `f50l1g41lb_user_otp_info()`, and `f50l1g41lb_otp_lock()` describe and lock factory/user OTP areas.
- `esmt_8c_spinand_table` and `esmt_c8_spinand_table` cover `F50L1G41LC`, `F50L1G41LB`, `F50D1G41LB`, and `F50D2G41KA`.
- `esmt_8c_spinand_manufacturer` and `esmt_c8_spinand_manufacturer` expose two manufacturer IDs using the same ops.

## Control Flow

During detection, `core.c` tries the ESMT descriptors based on manufacturer ID and initializes the matching table entry. Parts with OTP definitions have `spinand->fact_otp` and `spinand->user_otp` populated, causing `core.c` to install MTD OTP operations through `otp.c`. OTP lock callbacks validate range and set the relevant vendor lock state.

## Dependencies

The file depends on the SPI-NAND core, MTD OOB layout helpers, and OTP abstractions declared in the SPI-NAND headers. Runtime OTP reads/writes are performed by `otp.c`; this file only supplies layout and lock/info hooks.

## Integration Points

The ESMT descriptors are listed in `core.c`'s manufacturer array and built by the SPI-NAND Makefile. Their OTP callbacks integrate with MTD factory/user OTP ioctls, while their OOB layout integrates with on-die ECC setup.

## Risks

The two manufacturer IDs make ID routing more complex; a table entry under the wrong descriptor would never match. OTP locking is irreversible on real hardware, so range checks and lock-bit semantics are high risk. Shared OOB layout across parts with different OOB sizes must remain valid for each geometry.

## Test/Build Signals

Build signal is successful compilation and linkage of both exported ESMT manufacturer symbols. Runtime signals include correct matching for both `0x8c` and `0xc8` manufacturer IDs, valid MTD OOB availability, working factory/user OTP info/read paths, and lock operations refusing invalid ranges before touching hardware.
