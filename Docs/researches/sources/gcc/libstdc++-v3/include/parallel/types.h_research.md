# Research: sources/gcc/libstdc++-v3/include/parallel/types.h

## Purpose
This header defines the fundamental enums and integer typedefs shared by GNU parallel mode.

## Important APIs/Data Structures
- Enums:
  - `_Parallelism`
  - `_AlgorithmStrategy`
  - `_SortAlgorithm`
  - `_MultiwayMergeAlgorithm`
  - `_PartialSumAlgorithm`
  - `_SplittingAlgorithm`
  - `_FindAlgorithm`
- Typedefs and constants:
  - `_SequenceIndex`
  - `_ThreadIndex`
  - `_CASable`
  - `_CASable_bits`
  - `_CASable_mask`

## Control Flow
There is no run-time control flow. The file establishes type-level vocabulary used everywhere else in the parallel library.

## Dependencies
- `<cstdlib>`, `<limits>`, and `<tr1/cstdint>`.
- Uses numeric limits to derive the number of usable bits in `_CASable`.

## Integration Points
- `settings.h` stores algorithm choices using these enums.
- `queue.h` and other concurrent primitives rely on `_CASable` and `_CASable_mask`.
- Tag and algorithm-dispatch layers use `_ThreadIndex` and `_SequenceIndex` pervasively.

## Risks
- The choice of `uint16_t` for `_ThreadIndex` is compact but caps representable thread counts.
- The packed-index approach assumes `_CASable` is wide enough to split into two useful halves.
- TR1 integer headers reflect legacy compatibility constraints.

## Test/Build Signals
- This file is foundational: many higher-level headers would fail to compile if these enums or widths drift unexpectedly.
- Static assertions would be a useful missing signal here, especially around `_CASable` width assumptions.
- Any change here has broad ABI and behavior implications across the parallel subsystem.
