# Research: sources/linux/drivers/mtd/nand/spi/winbond.c

## Purpose

This file supports Winbond SPI-NAND devices, including W25 and W35 families. It defines SDR, DTR, and octal operation variants, vendor operation checks, multi-target selection, several OOB layouts, ECC decoding, and high-speed/variable-configuration setup.

## Important APIs/Data Structures

- Operation variant groups include `read_cache_octal_variants`, `write_cache_octal_variants`, `update_cache_octal_variants`, `read_cache_dual_quad_dtr_variants`, and standard cache variants.
- `winbond_w35_ops` and `winbond_w25_ops` list vendor operations that the core validates.
- OOB layouts include `w25m02gv_ooblayout`, `w25n01kv_ooblayout`, `w25n02kv_ooblayout`, `w25n01jw_ooblayout`, and `w35n01jw_ooblayout`.
- `w25m02gv_select_target()` selects targets for stacked-die parts.
- `w25n02kv_ecc_get_status()`, `w25n0xjw_hs_cfg()`, `w35n0xjw_write_vcr()`, and `w35n0xjw_vcr_cfg()` implement vendor-specific status and configuration.
- `winbond_spinand_table` lists W25N/W25M/W35N devices with geometry, flags, vendor ops, ECC info, and configuration hooks.

## Control Flow

The core matches the Winbond manufacturer ID, initializes the selected table entry, validates required vendor operations, and chooses the fastest supported operation variants. Manufacturer init runs `winbond_spinand_init()`, which configures high-speed or variable configuration register behavior for parts that need it. Multi-target devices use the select-target callback before I/O. ECC callbacks run after reads for devices with non-generic status encodings.

## Dependencies

The file depends on SPI-NAND core helpers, SPI MEM operation support, MTD OOB layouts, and the core's ODTR/SSDR configuration flow. Target selection depends on generic `spinand_select_target()` calling the installed callback.

## Integration Points

`winbond_spinand_manufacturer` is in the core manufacturer list. Vendor op arrays are capability checks in `spinand_support_vendor_ops()`. Device-specific `configure_chip` hooks integrate with `spinand_configure_chip()` for SSDR/ODTR setup.

## Risks

This file spans standard, high-speed DTR, octal, stacked-die, and multi-LUN-like devices, so table flags and operation variants are easy to mismatch. VCR writes and high-speed configuration can make the device unreachable if done in the wrong bus mode. Target selection errors on W25M-style parts can read or program the wrong die.

## Test/Build Signals

Build signal is clean compilation of `winbond.o`. Runtime signals include successful detection across W25/W35 devices, correct vendor-op capability filtering, ODTR/octal setup only on capable controllers, target switching on W25M02GV, and ECC status reporting from W25N02KV-family reads.
