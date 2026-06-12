# Research: sources/linux/lib/crypto/arm64/polyval-ce-core.S

## Purpose

This arm64 assembly file implements PMULL accelerated POLYVAL multiplication and multi-block accumulation for GF(2^128) authentication.

## Important APIs/Data Structures

The exported functions are `polyval_mul_pmull(struct polyval_elem *a, const struct polyval_elem *b)` and `polyval_blocks_pmull(struct polyval_elem *acc, const struct polyval_key *key, const u8 *data, size_t nblocks)`. It defines `STRIDE_BLOCKS` as 8 and macros for Karatsuba multiplication, Montgomery reduction, full strides, and partial strides.

## Control Flow

Single multiplication loads two 128-bit operands, performs Karatsuba carryless multiplication using PMULL, reduces the 256-bit product, and stores the result. Multi-block processing uses eight precomputed key powers, accumulates full eight-block strides, handles remaining blocks with a partial-stride path, reduces, and writes back the accumulator.

## Dependencies

It includes `<linux/linkage.h>` and requires PMULL/ASIMD instruction support. The C wrapper in `gf128hash.h` performs feature and SIMD checks before entry.

## Integration Points

`sources/linux/lib/crypto/arm64/gf128hash.h` calls these routines from POLYVAL key preparation, single multiplication, and block processing when `have_pmull` is enabled.

## Risks

The key-power order and POLYVAL field convention must match the generic code. Reduction constants and partial-stride indexing are correctness-critical for authentication tags.

## Test and Build Signals

Signals include POLYVAL known-answer tests, multi-block tests covering 1 through more than 8 blocks, AES-GCM-SIV style integration tests, and generic parity for every tail length.
