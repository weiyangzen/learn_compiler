# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_flat_map.h

## Purpose
`sanitizer_flat_map.h` provides compact integer-indexed map templates for sanitizer allocator and metadata code. It supports both fully allocated fixed arrays and lazily mapped two-level arrays.

## Important APIs/Data Structures
`FlatMap<T, kSize, AddressSpaceViewTy>` stores `T map_[kSize]` directly. `TwoLevelMap<T, kSize1, kSize2, AddressSpaceViewTy>` stores an atomic top-level pointer table and mmaps second-level arrays on demand. Aliases `FlatByteMap` and `TwoLevelByteMap` specialize to `u8`.

## Control Flow
`FlatMap::Init` zeroes the array and index access is direct. `TwoLevelMap::operator[]` computes the first- and second-level indexes, performs a relaxed pointer load, and calls `Create` if missing. `Create` locks, rechecks with acquire semantics, maps memory, and publishes it with release semantics.

## Dependencies
The header includes sanitizer atomics, common helpers, internal definitions, local address-space view support, and mutex primitives. It depends on `MmapOrDie`, `UnmapOrDie`, `RoundUpTo`, page-size helpers, and atomic memory-order operations.

## Integration Points
Allocator and runtime metadata structures can use these maps where index ranges are known at compile time. `AddressSpaceView` allows the same map shape to work with local or alternative address-space accessors.

## Risks
`kSize2` must be a power of two. `contains` for `TwoLevelMap` only reports whether a second-level map has been allocated, not whether a value is nonzero. Relaxed load use relies on pointer-dependency assumptions documented in the file.

## Test/Build Signals
Tests should cover initialization, lazy creation, concurrent access, `MemoryUsage`, `TestOnlyUnmap`, bounds checks in debug builds, and non-default address-space views.
