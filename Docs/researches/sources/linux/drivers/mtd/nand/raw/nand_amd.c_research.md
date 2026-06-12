# Research: sources/linux/drivers/mtd/nand/raw/nand_amd.c

## Purpose

`nand_amd.c` provides manufacturer-specific raw NAND hooks for AMD/Spansion/Cypress NAND devices. It adjusts extended-ID decoding for a known Spansion S30ML-P ORNAND erase-block-size ambiguity and sets conservative bad-block-marker scan options for Cypress/AMD SLC NANDs.

## Important APIs and Data Structures

- `amd_nand_decode_id()` is the manufacturer detect hook. It receives `struct nand_chip`, retrieves the MTD and memory-organization structures, delegates generic extended-ID parsing to `nand_decode_ext_id()`, then applies a Spansion-specific eraseblock correction when the ID bytes match the documented pattern.
- `amd_nand_init()` is the manufacturer init hook. For SLC devices, it adds `NAND_BBM_FIRSTPAGE`, `NAND_BBM_SECONDPAGE`, and `NAND_BBM_LASTPAGE` to `chip->options`.
- `amd_nand_manuf_ops` exports the hook table with `.detect` and `.init` for the NAND manufacturer core.
- The code uses `struct nand_memory_organization` to update `pages_per_eraseblock` and uses `mtd_info->erasesize` to keep MTD geometry consistent.

## Control Flow

During NAND identification, the raw NAND core invokes `amd_nand_manuf_ops.detect`. The hook first performs normal extended-ID decoding, then checks for a nonzero fifth ID byte followed by zero sixth through eighth ID bytes and a 512-byte page size. For that pattern, it recomputes `pages_per_eraseblock` from a 256-page base shifted by low bits from ID byte 3, then updates `mtd->erasesize`.

During manufacturer initialization, the core invokes `amd_nand_manuf_ops.init`. If `nand_is_slc(chip)` is true, the hook expands bad-block-marker scan coverage to the first, second, and last page of each block. It returns success without allocating resources or installing page-operation callbacks.

## Dependencies

The file depends on raw NAND internal declarations through `internals.h`, including manufacturer ops, ID decoding helpers, NAND memory-organization accessors, SLC detection, and bad-block-marker option flags. It does not interact directly with platform devices, MMIO, IRQs, clocks, or MTD registration.

## Integration Points

- The symbol `amd_nand_manuf_ops` is consumed by the raw NAND manufacturer table elsewhere in the NAND core.
- Geometry correction integrates with the generic NAND ID decode path by running after `nand_decode_ext_id()`.
- Bad-block-marker behavior integrates with the generic NAND bad-block scanning code through `chip->options`.
- MTD geometry integration happens by updating `mtd->erasesize` after `memorg->pages_per_eraseblock` is corrected.

## Risks

- The eraseblock correction is keyed to a narrow ID-byte pattern and 512-byte page size. Incorrectly matching a different device would alter erase geometry.
- The hook updates both NAND memory organization and MTD erasesize; future core changes must keep those fields synchronized.
- Broadening SLC bad-block-marker scanning to first, second, and last page is conservative but may affect scan behavior on devices with unusual marker conventions.
- The file relies on generic ID decoding first, so any change in `nand_decode_ext_id()` can affect the inputs this vendor fix observes.

## Test and Build Signals

- Build coverage requires raw NAND core compilation with AMD manufacturer support included through the manufacturer table.
- Identification tests should verify normal AMD/Spansion/Cypress chips still use generic extended-ID geometry unless the exact Spansion repeating-ID pattern is present.
- A matching Spansion S30ML-P style ID should produce the corrected `pages_per_eraseblock` and `mtd->erasesize`.
- SLC devices should show bad-block scanning configured for first, second, and last block pages; non-SLC devices should not gain those flags from this hook.
