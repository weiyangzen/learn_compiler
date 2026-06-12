# Research: sources/llvm-project/libc/src/__support/HashTable/bitmask.h

## Purpose
Provides common bitmask adaptor types and selects the generic or SSE2 control-byte group backend for the hash table.

## Important APIs/Data Structures
`BitMaskAdaptor<T, WORD_STRIDE>` wraps a backend word and provides `any_bit_set` and `lowest_set_bit_nonzero`. `IteratableBitMaskAdaptor<BitMask>` adds iteration by repeatedly clearing the lowest set bit. The header includes `sse2/bitmask_impl.inc` or `generic/bitmask_impl.inc`.

## Control Flow
Compile-time macros choose the backend: SSE2 plus explicit SIMD optimization selects the SIMD implementation; otherwise the generic implementation is included.

## Dependencies
It depends on stdint proxy, bit helpers, config macros, and CPU feature properties.

## Integration Points
`table.h` uses `Group`, `BitMask`, and `IteratableBitMask` from the selected backend to scan control bytes during find/insert/iteration.

## Risks
Only masks with exactly one set bit per lane are safe to iterate, hence the separate iterable adaptor. `lowest_set_bit_nonzero` assumes nonzero word. Backend stride differences must match control-byte encoding.

## Test/Build Signals
Tests should exercise generic and SSE2 backends, empty masks, occupied masks, byte matches, and iterator behavior over multiple set lanes.
