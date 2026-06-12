# Research: sources/linux/drivers/mtd/nand/raw/nand_onfi.c

## Purpose

`nand_onfi.c` implements ONFI identification and parameter-page parsing for raw NAND devices. It validates ONFI signatures, reads and recovers parameter pages, extracts geometry, timing, feature, and ECC requirement data, handles extended parameter pages, and stores normalized ONFI state in `chip->parameters`.

## Important APIs/Data Structures

- `onfi_crc16()` computes the ONFI CRC used for parameter and extended-parameter validation.
- `nand_onfi_detect()` is the main ONFI detection routine and returns positive detection, zero for non-ONFI, or negative errors.
- `nand_flash_detect_ext_param_page()` parses the ONFI extended parameter page and type-2 ECC section.
- `nand_bit_wise_majority()` reconstructs a parameter page from three bad copies by majority voting.
- `struct nand_onfi_params`, `struct onfi_params`, `struct onfi_ext_param_page`, `struct onfi_ext_section`, and `struct onfi_ext_ecc_info` are the key ONFI data containers used here.

## Control Flow

Detection begins with `nand_readid_op(chip, 0x20, ...)` and requires the `"ONFI"` signature. The code allocates three parameter-page buffers, reads each page using either READ PARAMETER plus data-in or change-column reads, and accepts the first page with a valid CRC. If all CRCs fail, it majority-votes the three copies and validates the recovered page.

After optional manufacturer fixup, the revision bitmask is translated to a numeric ONFI version. The routine sanitizes manufacturer/model strings, stores a duplicated model string, fills memory geometry into both `nand_memory_organization` and `mtd_info`, sets bus-width options, and derives ECC requirements either from the basic `ecc_bits` field or from the extended parameter page. It then records SET/GET FEATURES support, read-cache support, timing values, supported SDR/NVDDR modes, vendor revision, and vendor bytes in an allocated `struct onfi_params`.

Failure paths free the parameter-page buffer and any allocated model string before returning.

## Dependencies

This file depends on raw NAND internals, MTD geometry fields, kernel allocation/string helpers, bit operations, endian conversion, and ONFI constants from included headers. It calls generic raw NAND operations such as `nand_readid_op()`, `nand_read_param_page_op()`, `nand_read_data_op()`, `nand_change_read_column_op()`, `nand_legacy_adjust_cmdfunc()`, and `nanddev_set_ecc_requirements()`.

## Integration Points

The generic raw NAND identification flow calls `nand_onfi_detect()` before manufacturer-specific init uses `chip->parameters.onfi`. Manufacturer hooks may fix the parameter page through `fixup_onfi_param_page`. Timing selection later consumes `chip->parameters.onfi` and feature bitmaps populated here. Controller capabilities affect whether the code uses data-only reads, change-column reads, or legacy command-function adjustment.

## Risks

ONFI parameter pages can be malformed, so geometry and ECC values are only as good as CRC validation, majority recovery, and manufacturer fixups. The code truncates non-power-of-two page/block counts to satisfy MTD expectations, which can hide trailing capacity. Extended parameter parsing requires change-column behavior that may not exist on constrained legacy controllers. Unsupported ONFI revision bits cause detection to abort after the model string may already have been allocated, so cleanup correctness matters.

## Test/Build Signals

Build signals include successful resolution of `onfi_crc16()` and `nand_onfi_detect()` from raw NAND core code. Runtime signals include successful ONFI model reporting, correct `mtd->writesize`, `oobsize`, and `erasesize`, populated SET/GET FEATURES timing bitmaps, warnings for failed extended parameter-page parsing, and the recovery warning followed by either successful detection or `"ONFI parameter recovery failed"` when all parameter copies are corrupt.
