# Research: sources/linux/lib/tests/siphash_kunit.c

## Purpose
This file validates kernel SipHash and HalfSipHash implementations against known reference test vectors for input lengths 0 through 63 and scalar helper variants.

## Important APIs/Data Structures
- `test_key_siphash` and `test_vectors_siphash[64]` define SipHash2-4 reference data.
- `test_key_hsiphash` and `test_vectors_hsiphash[64]` define architecture-width-dependent HalfSipHash reference data.
- `chk()` wraps `KUNIT_EXPECT_EQ_MSG` for vector comparisons.
- Aligned and intentionally unaligned input buffers test both access paths.

## Control Flow
`siphash_test()` fills input bytes incrementally, then for each length checks `siphash()` and `hsiphash()` on aligned and unaligned buffers. It also validates specialized helpers for one to four `u64` and `u32` inputs against the corresponding vector positions.

## Dependencies
The file depends on KUnit, `<linux/siphash.h>`, string/kernel helpers, errno, module metadata, `BITS_PER_LONG`, and `SIPHASH_ALIGNMENT`.

## Integration Points
The suite registers as `siphash`. It protects hash functions used in hashtables and keyed short-input hashing where stable reference-vector behavior matters.

## Risks
HalfSipHash vectors differ between 64-bit and 32-bit builds, so architecture selection must match `BITS_PER_LONG`. The test uses static reference vectors; any intentional algorithm variant or round-count change must update expectations.

## Test/Build Signals
Passing indicates aligned, unaligned, streaming-length, and scalar helper forms all match reference vectors. Failure messages identify SipHash or HalfSipHash, alignment, and input length/helper variant.
