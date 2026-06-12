# Research: sources/linux/drivers/mtd/nand/spi/gigadevice.c

## Purpose

This file provides GigaDevice SPI-NAND support for a large family of GD5F devices. It supplies chip tables, operation variants, multiple OOB layouts, continuous-read hooks, private state, and custom ECC status decoding for several device generations.

## Important APIs/Data Structures

- `struct gigadevice_priv` stores vendor private data used by ECC-status and continuous-read helper paths.
- Several `SPINAND_OP_VARIANTS` groups cover normal, feature-rich, and GQ5/GQ6 operation patterns.
- OOB layouts include `gd5fxgq4xa_ooblayout`, `gd5fxgqx_variant2_ooblayout`, and `gd5fxgq4xc_oob_256_ops`.
- ECC callbacks include `gd5fxgm9_ecc_get_status()`, `gd5fxgq4xa_ecc_get_status()`, `gd5fxgq4uexxg_ecc_get_status()`, `gd5fxgq5xexxg_ecc_get_status()`, and `gd5fxgq4ufxxg_ecc_get_status()`.
- `gd5fxgm9_spinand_init()`/cleanup allocate and release manufacturer private data.
- `gigadevice_spinand_table` is the large chip table exported through `gigadevice_spinand_manufacturer`.

## Control Flow

The SPI-NAND core matches the GigaDevice manufacturer, walks the table, and installs geometry, flags, OOB layout, ECC callback, read-retry/continuous-read hooks where present, and operation variants. For chips that require private vendor state, manufacturer init allocates `spinand->priv`; cleanup releases it. Page reads are performed by `core.c`, which later delegates ECC decoding to the installed GigaDevice callback.

## Dependencies

The file depends on SPI-NAND core macros, SPI MEM operation support, MTD OOB layout helpers, and exported core helpers such as `spinand_read_reg_op()`/`spinand_write_reg_op()` for vendor feature/status access.

## Integration Points

`gigadevice_spinand_manufacturer` is linked into `spinand.o` and listed in `core.c`. Its init/cleanup hooks run from `spinand_manufacturer_init()` and `spinand_manufacturer_cleanup()`. Continuous-read hooks influence `core.c`'s `spinand_cont_read_init()` and continuous page-read path.

## Risks

This table covers many similar IDs with different OOB sizes, ECC strengths, plane counts, and status encodings, so table-entry drift is a major risk. Private state must be allocated only for chips whose callbacks need it and cleaned on all failure paths. Continuous-read enablement can expose controller chip-select limitations and must fall back correctly.

## Test/Build Signals

Build signal is successful compilation and linkage of `gigadevice.o`. Runtime signals include correct ID matching across GD5F families, successful manufacturer init/cleanup, correct OOB availability for 64/128/256-byte OOB parts, ECC statistics matching each callback's encoding, and continuous read falling back cleanly if unsupported.
