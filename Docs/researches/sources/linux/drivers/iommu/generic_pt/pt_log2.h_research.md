# Research: sources/linux/drivers/iommu/generic_pt/pt_log2.h

## Purpose
This header provides small log2-based arithmetic and bit-position helpers used to avoid expensive division/modulo in generic page-table address calculations.

## Important APIs/Data Structures
Important macros include `log2_to_int_t()`, `log2_to_max_int_t()`, `log2_div_t()`, `log2_div_eq_t()`, `log2_mod_t()`, `log2_mod_eq_max_t()`, `log2_set_mod_t()`, `log2_set_mod_max_t()`, and `log2_mul_t()`. It also defines typed dispatch for `fls_t()`, `ffs_t()`, and `ffz_t()` with 32- and 64-bit variants.

## Control Flow
The functions are inline or macro-only. Runtime dispatch chooses 32-bit or 64-bit helper implementations based on the type size. `ffz64()` handles platforms where `unsigned long` is narrower than `u64`.

## Dependencies
It depends on Linux bitops and limits headers. `pt_defs.h`, `pt_iter.h`, and format headers use these helpers heavily for index, page-size, and address-prefix calculations.

## Integration Points
The generic walker and map code use these helpers instead of raw shifts/masks to keep operations type-aware and consistent across 32-bit and 64-bit VA/OA types.

## Risks
Most helpers assume the log2 operand is in range for the target type. Some functions document undefined behavior for zero/all-ones inputs, relying on callers to avoid invalid cases.

## Test/Build Signals
Static assertions validate basic identities at compile time. `kunit_generic_pt.h` includes explicit bitops tests for edge cases and random values.
