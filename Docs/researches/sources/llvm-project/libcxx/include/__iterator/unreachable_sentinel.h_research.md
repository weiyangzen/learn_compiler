# Research: sources/llvm-project/libcxx/include/__iterator/unreachable_sentinel.h

## Purpose
Defines C++20 `std::unreachable_sentinel_t`, a sentinel that never compares equal to any weakly incrementable iterator.

## Important APIs/Data Structures
Provides `unreachable_sentinel_t` with equality comparison returning false and inline constexpr `unreachable_sentinel`.

## Control Flow
Comparison with any weakly incrementable iterator always returns false, modeling an unbounded range end.

## Dependencies
Uses iterator concepts and configuration macros. Observed includes in this header: `__config`, `__iterator/concepts.h`. Feature/availability gates observed: C++20.

## Integration Points
Used by infinite ranges/views and algorithms that intentionally operate until another bound stops iteration.

## Risks
Misuse with algorithms expecting termination can create infinite loops. Availability and comparison constraints must remain C++20-only.

## Test/Build Signals
Compile comparisons with weakly incrementable iterators, verify inequality behavior, use with simple infinite ranges and bounded algorithms, and absence in older standards.
