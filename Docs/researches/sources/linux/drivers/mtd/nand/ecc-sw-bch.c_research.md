# Research: sources/linux/drivers/mtd/nand/ecc-sw-bch.c

## Purpose

This file implements the software BCH NAND ECC engine. It uses the kernel BCH library to calculate, correct, and integrate multi-bit ECC with the generic NAND ECC engine framework.

## Important APIs/Data Structures

- `nand_ecc_sw_bch_calculate` encodes one ECC step and applies an erased-page ECC mask.
- `nand_ecc_sw_bch_correct` decodes BCH syndromes, flips corrected data bits, and returns the number of corrected errors or `-EBADMSG`.
- `nand_ecc_sw_bch_init_ctx` and `nand_ecc_sw_bch_cleanup_ctx` allocate and free engine context, BCH state, request-tweaking buffers, and ECC work buffers.
- `struct nand_ecc_sw_bch_conf` is the private context stored in `nand->ecc.ctx.priv`.
- `nand_ecc_sw_bch_engine_ops` wires the implementation into the generic ECC framework.

## Control Flow

- Context initialization requires large-page NAND, installs the large-page OOB layout if needed, applies user step size and strength or defaults to 512-byte steps and strength four, optionally maximizes strength from available OOB, allocates buffers, initializes BCH parameters, and validates the OOB ECC byte count.
- BCH initialization computes the Galois-field order and correction capability from step size and ECC bytes, allocates BCH state, computes the erased-page mask, and validates code size and step-size limits.
- For ECC writes, `prepare_io_req` tweaks partial requests to full-page/OOB coverage, calculates ECC for each step, and places ECC bytes in OOB.
- For ECC reads, `finish_io_req` retrieves ECC bytes from OOB, recalculates ECC over read data, corrects each step, updates `mtd->ecc_stats`, restores the original request, and returns maximum corrected bitflips.
- Raw operations and OOB-only operations bypass the software ECC work.

## Dependencies

- Depends on the generic BCH library selected by `CONFIG_MTD_NAND_ECC_SW_BCH`.
- Uses generic NAND ECC request-tweaking helpers and MTD OOB layout APIs.
- Consumes declarations from `<linux/mtd/nand-ecc-sw-bch.h>`.

## Integration Points

- Selected by `nand_ecc_get_sw_engine` when the user/default ECC algorithm is BCH and engine type is software.
- Uses generic large-page OOB layout unless a controller already supplied one.
- Updates MTD ECC statistics for corrected and failed chunks.

## Risks

- BCH parameter derivation is sensitive to step size, strength, and available OOB bytes.
- The engine explicitly does not protect free OOB bytes or bad-block markers.
- Full-page request tweaking means callers must always pair prepare and finish to restore original request buffers.
- The source snapshot contains a duplicated fragment around `code_size = DIV_ROUND_UP(...)`, which is a build-risk signal for this copy.

## Test/Build Signals

- Build signal: enabling `MTD_NAND_ECC_SW_BCH` should also select `BCH` and expose `nand_ecc_sw_bch_get_engine`.
- Configuration signal: small-page NAND should fail BCH context initialization.
- Runtime signal: injected bit errors up to configured strength should be corrected and reflected in `mtd->ecc_stats.corrected`; beyond strength should increment `failed`.
- Layout signal: `mtd_ooblayout_count_eccbytes` must equal `nsteps * code_size`.
