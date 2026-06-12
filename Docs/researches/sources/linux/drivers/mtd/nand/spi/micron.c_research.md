# Research: sources/linux/drivers/mtd/nand/spi/micron.c

## Purpose

This file provides Micron SPI-NAND support. It defines operation variants, OOB layouts for 4-bit and 8-bit ECC devices, multi-target selection, ECC decoding, and OTP callbacks for selected MT29F parts.

## Important APIs/Data Structures

- `quadio_read_cache_variants`, `x4_read_cache_variants`, `x4_write_cache_variants`, and related x1 variants describe supported cache I/O paths.
- `micron_8_ooblayout` and `micron_4_ooblayout` define OOB layout for different ECC strengths.
- `micron_select_target()` switches die targets on multi-target devices.
- `micron_8_ecc_get_status()` decodes Micron ECC status for stronger ECC devices.
- `mt29f2g01abagd_*` functions implement OTP lock detection, OTP info, and OTP lock operations.
- `micron_spinand_table` lists MT29F devices with geometry, `SPINAND_HAS_CR_FEAT_BIT`, target-select hooks, ECC info, and OTP layouts where supported.
- `micron_spinand_init()` handles CR feature-bit configuration when needed.

## Control Flow

The SPI-NAND core matches the Micron manufacturer ID and initializes the selected chip entry. Multi-target entries install `micron_select_target()` so `spinand_select_target()` can switch dies before I/O. OTP-capable entries cause the core to install MTD OTP operations. Manufacturer init may update continuous-read-related feature bits for devices flagged with `SPINAND_HAS_CR_FEAT_BIT`.

## Dependencies

The file depends on SPI-NAND core helper APIs, the MTD OOB layout API, and the shared OTP implementation in `otp.c`. It also relies on the core to call target selection before page and block operations.

## Integration Points

`micron_spinand_manufacturer` is part of `core.c`'s manufacturer table. OOB layouts and ECC callbacks feed on-die ECC setup. OTP callbacks integrate with MTD OTP info/read/write/lock operations through `spinand_set_mtd_otp_ops()`.

## Risks

Multi-die devices require correct target selection; a missing or wrong callback would direct operations to the wrong die. OTP lock state is persistent and must not be set for invalid ranges. OOB layouts differ between 4-bit and 8-bit ECC parts, and table mistakes can corrupt metadata. CR feature-bit handling must not leave the chip in a mode incompatible with selected operations.

## Test/Build Signals

Build signal is successful compilation of `micron.o`. Runtime signals include correct identification of MT29F devices, working target switching on multi-die chips, accurate ECC strength/OOB availability, valid OTP info/read behavior on OTP-capable parts, and clean behavior after suspend/resume reinitialization.
