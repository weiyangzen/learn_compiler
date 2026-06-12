# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_size_class_map.h

## Purpose
Provides the compile-time size-to-class and class-to-size mapping used by sanitizer primary allocators and thread caches. The mapping balances fast arithmetic conversion, bounded internal fragmentation, and per-class cache sizing without lookup tables.

## Important APIs/Data Structures
- `SizeClassMap<kNumBits, kMinSizeLog, kMidSizeLog, kMaxSizeLog, kMaxNumCachedHintT, kMaxBytesCachedLog>`: template describing one complete size-class policy.
- Key constants:
  `kMaxSize`, `kNumClasses`, `kLargestClassID`, `kBatchClassID`, `kMaxNumCachedHint`.
- Static methods:
  `Size(class_id)` converts class id to rounded allocation size.
  `ClassID(size)` maps a requested size to the smallest class that fits it.
  `MaxCachedHint(size)` estimates per-thread cache occupancy for a class.
  `Print()` dumps the derived class table.
  `Validate()` checks monotonicity and inverse mapping properties.
- Predefined policies:
  `DefaultSizeClassMap`, `CompactSizeClassMap`, `VeryCompactSizeClassMap`, `DenseSizeClassMap`, `VeryDenseSizeClassMap`.

## Control Flow
`Size` uses a piecewise scheme: exact multiples up to `kMidSize`, then logarithmic ranges with `kNumBits` significant bits controlling the step size. `ClassID` mirrors that logic by extracting the most significant set bit and high/low fractional bits to round into the correct class. `MaxCachedHint` bounds per-class cache depth by both object count and total cached bytes. `Validate` exhaustively checks the forward and reverse mapping over the full size range, making it a built-in invariant checker for a chosen policy.

## Dependencies
- Must be included from `sanitizer_allocator.h`.
- Uses `MostSignificantSetBitIndex`, `Max`, `Min`, `Printf`, `CHECK`, `DCHECK`, and `COMPILER_CHECK` from common sanitizer support.

## Integration Points
Primary allocators, transfer batches, and thread-local caches depend on this map to choose slab sizes and cache limits. The special `kBatchClassID` is explicitly reserved for `TransferBatch`-like metadata and therefore links allocator geometry to batching internals.

## Risks
- The arithmetic is compact but subtle; changing template parameters can silently create inefficient or invalid class layouts unless `Validate()` is exercised.
- `ClassID(size)` returns `0` for sizes above `kMaxSize`, so callers must treat class `0` as invalid for nonzero requests.
- The `kBatchClassID` size is only an estimate in this file and must not be mistaken for the true runtime `sizeof(TransferBatch)` where exact layout matters.

## Test/Build Signals
The strongest signal is invoking `SizeClassMap::Validate()` in allocator tests for each selected map. Build coverage across multiple sanitizer tools is also important because different tools choose different predefined maps and cache-density tradeoffs.
