# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_range.h

## Purpose
This header defines the lightweight `Range` type and declares the common intersection helper for address ranges. It is the public contract consumed by `sanitizer_range.cpp`.

## Important APIs/Data Structures
`Range` stores `begin` and `end` as `uptr`. The header also provides equality/inequality operators and declares `Intersect` over `ArrayRef<Range>` and an `InternalMmapVectorNoCtor<Range>` output buffer.

## Control Flow
The header itself contains no runtime algorithm except trivial comparisons. Its main role is to standardize the representation expected by the intersection implementation.

## Dependencies
It includes `sanitizer_common.h` and `sanitizer_array_ref.h` for integer types and lightweight span handling. Callers also need access to sanitizer vector types for the `Intersect` output.

## Integration Points
The type is suited for any sanitizer subsystem that tracks address intervals, including module ranges or memory-layout filters. Because the operators are inline, it also works naturally with tests and generic containers.

## Risks
The header does not enforce ordering or non-emptiness of ranges; that burden falls on callers and on `Intersect`'s runtime checks. A misspelled comment (`Contais`) is harmless but signals this file is intentionally minimal rather than heavily curated.

## Test/Build Signals
Build validation is straightforward because this is a small header-only contract. Useful tests check that callers agree on range semantics and that equality compares both endpoints exactly.
