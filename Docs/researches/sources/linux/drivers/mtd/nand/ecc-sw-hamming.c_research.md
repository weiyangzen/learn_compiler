# Research: sources/linux/drivers/mtd/nand/ecc-sw-hamming.c

## Purpose

This file implements software Hamming ECC for NAND. It can calculate and correct one-bit errors per 256- or 512-byte step and plugs that algorithm into the generic NAND ECC engine framework.

## Important APIs/Data Structures

- Lookup tables `invparity`, `bitsperbyte`, and `addressbits` accelerate parity calculation and bit-location decoding.
- `ecc_sw_hamming_calculate` is the low-level 3-byte ECC generator with optional SmartMedia byte ordering.
- `ecc_sw_hamming_correct` is the low-level data/ECC correction routine.
- `nand_ecc_sw_hamming_calculate`, `nand_ecc_sw_hamming_correct`, `nand_ecc_sw_hamming_init_ctx`, and `nand_ecc_sw_hamming_cleanup_ctx` are NAND-framework-facing helpers.
- `struct nand_ecc_sw_hamming_conf` stores request-tweaking state, code size, work buffers, and SmartMedia ordering.
- `nand_ecc_sw_hamming_engine_ops` exposes the generic engine callbacks.

## Control Flow

- Context initialization installs a default small-page or large-page Hamming OOB layout when none exists, sets software Hamming configuration with strength one, chooses a 256- or 512-byte step size, allocates private buffers, and records step count and total ECC bytes.
- Write preparation expands partial requests if needed, calculates 3 ECC bytes for each step, and writes them into OOB through the MTD layout.
- Read finish retrieves ECC bytes from OOB, recalculates per-step ECC, corrects one-bit data errors or detects ECC-byte-only errors, updates MTD ECC statistics, restores the original request, and returns the maximum bitflips.
- Raw operations and OOB-only operations bypass ECC processing.

## Dependencies

- Uses generic NAND ECC request-tweaking helpers and OOB layout functions from `ecc.c`.
- Consumes public declarations from `<linux/mtd/nand-ecc-sw-hamming.h>`.
- Depends on byte-order handling and standard kernel allocation/module facilities.

## Integration Points

- `nand_ecc_get_sw_engine` selects this engine when the software ECC algorithm is Hamming.
- `CONFIG_MTD_NAND_ECC_SW_HAMMING_SMC` or private context can enable SmartMedia byte ordering.
- Older small-page and large-page one-bit ECC NAND layouts rely on this implementation.

## Risks

- The algorithm assumes 256- or 512-byte steps; unsupported step sizes are coerced to 256 in context initialization.
- The implementation does not protect free OOB bytes or bad-block markers.
- Hamming strength is only one bit per step and may be too weak for modern NAND devices.
- Request tweaking requires strict prepare/finish pairing.
- The source snapshot contains duplicated lines near allocation and comments, which should be compile/review checked.

## Test/Build Signals

- Build signal: enabling `MTD_NAND_ECC_SW_HAMMING` should expose `nand_ecc_sw_hamming_get_engine` and low-level calculate/correct symbols.
- Algorithm signal: single-bit data flips should be corrected, single-bit ECC flips should be tolerated, and multi-bit errors should return `-EBADMSG`.
- Layout signal: OOB sizes 8, 16, 64, and 128 should select the expected default layouts.
- Integration signal: `mtd->ecc_stats.corrected` and `failed` should reflect corrected and uncorrectable read results.
