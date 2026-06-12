# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_size_class_map.h

## Purpose

This header defines the table-free size-class mapping used by sanitizer primary allocators. It maps requested allocation sizes to class IDs and class IDs back to rounded allocation sizes while providing thread-cache sizing hints.

## Important APIs/Data Structures

`SizeClassMap<kNumBits, kMinSizeLog, kMidSizeLog, kMaxSizeLog, kMaxNumCachedHintT, kMaxBytesCachedLog>` exposes constants including `kMaxNumCachedHint`, `kMaxSize`, `kNumClasses`, `kLargestClassID`, `kBatchClassID`, and `kNumClassesRounded`. Methods include `Size`, `ClassID`, `MaxCachedHint`, `Print`, and `Validate`. Typedefs provide standard configurations: `DefaultSizeClassMap`, `CompactSizeClassMap`, `VeryCompactSizeClassMap`, `DenseSizeClassMap`, and `VeryDenseSizeClassMap`.

## Control Flow

For sizes up to `kMidSize`, classes grow linearly in `kMinSize` steps. Above that, `ClassID` computes a logarithmic bucket from the most significant set bit plus selected high bits, and `Size` reconstructs the rounded size from the class ID. `MaxCachedHint` caps per-class cache entries by both item count and total cached bytes. `Validate` checks round-trip and boundary behavior over all classes and sizes.

## Dependencies

This file is included inside `sanitizer_allocator.h` and depends on sanitizer math helpers such as `MostSignificantSetBitIndex`, `Max`, `Min`, `Printf`, `CHECK`, `COMPILER_CHECK`, and integer types.

## Integration Points

Primary allocators use the map for allocation routing, chunk size computation, cache sizing, batch sizing, and determining the maximum size handled by the primary. Local caches and transfer batches rely on `kMaxNumCachedHint` and `kBatchClassID`.

## Risks

Template parameters define allocator ABI-like layout: changing them affects size classes, cache pressure, memory overhead, and maximum primary allocation size. `ClassID` returns 0 for oversized requests, so callers must treat class 0 as invalid or secondary allocation. Incorrect `kBatchClassID` handling would break 32-bit transfer batch storage.

## Test/Build Signals

Signals include allocator validation tests that call `Validate`, compiler-rt builds for each size-class-map typedef, allocation boundary tests around every class size, and performance/regression tests for cache hit behavior.
