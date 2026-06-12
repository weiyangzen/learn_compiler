# Research: sources/llvm-project/libc/test/src/__support/HashTable/bitmask_test.cpp

## Purpose
This file tests bit-mask adaptors used by libc hash table group probing. It verifies lowest-set-bit reporting and iteration for single-bit and multi-bit stride masks.

## Important APIs/Data Structures
The aliases are `ShortBitMask = BitMaskAdaptor<uint16_t, 1>` and `LargeBitMask = BitMaskAdaptor<uint64_t, 8>`. `IteratableBitMaskAdaptor` wraps those masks for range-style iteration.

## Control Flow
The tests initialize all-bits-set or high-bit-per-byte patterns, shift the raw data across iterations, and assert that `lowest_set_bit_nonzero()` or iterator output matches the expected slot index. Single-bit tests cover 16 positions; multi-bit tests cover 8 stride groups.

## Dependencies
It depends on `HashTable/bitmask.h`, libc config macros, and the unit test framework.

## Integration Points
These helpers are used by grouped hash table probing to turn SIMD-like control-byte comparisons into slot indexes. Correct iteration is required by match and available-slot scans.

## Risks
The tests cover deterministic mask shapes, not arbitrary sparse masks. Multi-bit semantics are tied to stride 8, matching control-byte use but not necessarily every possible adaptor configuration.

## Test/Build Signals
Passing indicates mask adapters compute first matching slot and iterate candidate slots correctly for the patterns used by hash table groups.
