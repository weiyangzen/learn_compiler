# Research: sources/llvm-project/libcxx/include/__memory/destroy.h

## Purpose
Provides destruction algorithms for iterator ranges and allocator-aware destruction.

## Important APIs/Data Structures
Defines internal `__destroy`, `__reverse_destroy`, `__allocator_destroy`, and public C++17 `destroy` and `destroy_n`.

## Control Flow
Forward destruction loops left-to-right calling `__destroy_at`. Reverse destruction decrements from the end. Allocator destruction calls `allocator_traits::destroy` for each element. `destroy_n` destroys exactly `n` elements and returns the advanced iterator.

## Dependencies
Uses `addressof`, allocator traits, construct/destroy helpers, and move utilities.

## Integration Points
Used by containers and uninitialized algorithms to clean up partially or fully constructed ranges.

## Risks
Exception guarantees rely on destructors not throwing. Reverse destruction must handle iterator boundaries exactly for partially constructed ranges.

## Test/Build Signals
Signals include destruction order tests, `destroy_n` return iterator, allocator-aware destroy dispatch, constexpr C++20 behavior, and nontrivial destructor counts.
