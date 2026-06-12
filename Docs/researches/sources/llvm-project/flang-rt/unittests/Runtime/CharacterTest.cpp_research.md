# Research: sources/llvm-project/flang-rt/unittests/Runtime/CharacterTest.cpp

## Purpose
Broad GoogleTest coverage for flang runtime character intrinsics and character descriptor helpers across `char`, `char16_t`, and `char32_t` element kinds.

## Important APIs/data structures
Defines typed test suites over `CharacterTypes` and helpers for padding, comparisons, extrema, allocation, searching, splitting, repetition, tokenization, and C-string conversion. Runtime APIs under test include character append/pad, adjust left/right, lexical comparisons, min/max, index/scan/verify, split forward/backward, repeat, tokenize forms, and `FCString`.

## Control flow
The file builds typed parameter tables, dispatches each table through helper functions, and checks results with gtest assertions. Scalar and descriptor-based helpers create character descriptors, allocate storage when needed, populate raw character data, invoke runtime character entry points, and validate returned positions, token descriptors, allocation behavior, padded output, and comparison signs.

## Dependencies
Depends on GoogleTest typed tests, runtime character APIs, descriptors, allocatable support, local test tools, and standard containers/functions.

## Integration points
Included in `RuntimeTests`; it validates the runtime layer used by lowered character intrinsic calls and character allocation paths.

## Risks
Coverage spans multiple character element widths, so byte length versus character count mistakes are a persistent risk. Tokenization and split behavior include many boundary cases where one-based Fortran indexing must match runtime descriptor offsets.

## Test/build signals
Successful execution enumerates many typed gtest cases. Failures usually indicate intrinsic semantic drift, descriptor length errors, or allocation/reallocation regressions.
