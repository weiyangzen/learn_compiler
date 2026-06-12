# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_range.h

## Purpose
Declares a minimal address range type and intersection helper for sanitizer_common.

## Important APIs/Data Structures
- `Range` stores `beg` and `end` and defines equality/inequality.
- `Intersect` accepts two `ArrayRef<Range>` inputs and appends intersections to an `InternalMmapVector<Range>` output.

## Control Flow
The header provides data representation only; implementation lives in `sanitizer_range.cpp`.

## Dependencies
Depends on `sanitizer_common.h` for common types, `ArrayRef`, and `InternalMmapVector`.

## Integration Points
Used wherever sanitizer runtime code needs to pass compact address intervals without pulling in heavier module structures.

## Risks
There is no invariant enforcement for `beg <= end`, sorted inputs, or non-overlap. Callers own output clearing decisions.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. Compile signals include successful inclusion from C++ sanitizer runtime files without STL dependencies.
