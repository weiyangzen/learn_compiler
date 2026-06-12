# Research: sources/linux/drivers/mtd/nand/raw/nand_jedec.c

## Purpose

`nand_jedec.c` detects and decodes JEDEC-compliant raw NAND parameter pages. It fills generic NAND/MTD geometry, model, capabilities, bus-width, and ECC requirements when ID-table and ONFI detection do not identify the chip.

## Important APIs/Data Structures

- `nand_jedec_detect()` is the file's exported detection routine.
- `struct nand_jedec_params` holds the parameter page read from the chip.
- `struct jedec_ecc_info` supplies ECC bits and codeword size from the JEDEC parameter page.
- `struct nand_memory_organization`, `struct mtd_info`, and `struct nand_ecc_props` receive decoded geometry and ECC requirements.
- `JEDEC_PARAM_PAGES` controls retrying up to three redundant parameter pages.

## Control Flow

`nand_jedec_detect()` first issues `nand_readid_op(chip, 0x40, ...)` and requires the returned signature to match `JEDEC`. It allocates a parameter-page buffer and decides whether follow-up redundant-page reads should use data-in operations or change-read-column operations.

The function reads up to three JEDEC parameter pages, validating each with `onfi_crc16()` over the first 510 bytes. If none validate, detection aborts as not identified. It then decodes the revision field, accepts JEDEC 1.0 or a vendor-specific version bit, sanitizes manufacturer/model strings, stores the model, records read-cache support, and fills page size, eraseblock size, OOB size, LUN count, plane count, eraseblocks per LUN, bits per cell, and 16-bit bus option.

For ECC, it reads the first ECC info record. Codeword sizes of at least `2^9` bytes are accepted and passed to `nanddev_set_ecc_requirements()` as strength and step size; smaller codeword sizes warn.

## Dependencies

- Uses raw NAND op helpers from `nand_base.c`: `nand_readid_op()`, `nand_read_param_page_op()`, `nand_read_data_op()`, and `nand_change_read_column_op()`.
- Uses `onfi_crc16()` and `sanitize_string()` despite decoding JEDEC data, sharing helpers with ONFI support.
- Depends on allocation helpers, endian conversion, JEDEC feature/option constants, and structures declared through `internals.h`.

## Integration Points

- `nand_detect()` calls this after ONFI detection fails and before falling back to static legacy/manufacturer decoding.
- Decoded geometry feeds subsequent shift calculations, ECC setup, interface setup, and BBT scanning in `nand_base.c`.
- The stored `chip->parameters.supports_read_cache` influences later continuous-read capability probing.
- The bus-width flag is checked against any controller-supplied bus-width assumption in core detection.

## Risks

- Invalid CRC on all redundant pages prevents JEDEC detection, so controller read-parameter/data-only behavior must be correct.
- The revision decoder only accepts specific bits; future JEDEC revisions may need updates.
- Eraseblock and block counts are rounded down to powers of two with `fls()` logic, matching existing ONFI behavior but potentially losing non-power-of-two detail.
- ECC decoding only uses `ecc_info[0]` and rejects codeword sizes below 512 bytes.

## Test/Build Signals

- A JEDEC part should return the `JEDEC` signature at read-ID address `0x40` and produce a valid CRC in one of the redundant parameter pages.
- Probe logs should show the model string from the parameter page and geometry matching the datasheet.
- Tests should cover controllers with and without `exec_op`, including data-only parameter continuation reads.
- ECC setup should receive nonzero requirements when the parameter page has a valid ECC info record.
