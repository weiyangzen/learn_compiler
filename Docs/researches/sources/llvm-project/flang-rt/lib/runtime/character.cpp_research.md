# Research: sources/llvm-project/flang-rt/lib/runtime/character.cpp

## Purpose
Implements Fortran character runtime operations and intrinsics for scalar and descriptor-based values, including comparison, concatenation, adjustment, substring search, trimming, repetition, C-string conversion, max/min reductions, `TOKENIZE`, and `SPLIT`.

## Important APIs/data structures
Exports many `RTDEF` entry points: `CharacterConcatenate`, `CharacterConcatenateScalar1`, `CharacterCompare*`, `CharacterAppend1`, `CharacterPad1`, `Adjustl`, `Adjustr`, `Index*`, `LenTrim*`, `Scan*`, `Repeat`, `FCString`, `Trim`, `Verify*`, `CharacterMax`, `CharacterMin`, `Tokenize`, `TokenizePositions`, and `Split*`. Helper templates support `char`, `char16_t`, and `char32_t`; descriptors represent array results and operands.

## Control flow
Most descriptor intrinsics compute result rank and extents from scalar/array conformance, allocate an allocatable result descriptor, then iterate elementwise using descriptor lower bounds and subscript increments. Search helpers implement forward/backward `INDEX`, `SCAN`, and `VERIFY`, with a bitset fast path for one-byte characters. `TOKENIZE` first analyzes token counts, allocates outputs, then fills token strings or first/last positions. `CharacterMax/Min` reallocates the accumulator when character length or rank changes.

## Dependencies
Uses descriptor allocation, `Terminator`, runtime memory helpers, `CppTypeFor`, `uint128`, bit population helpers, and C library memory functions. Character kinds are selected from CFI type codes.

## Integration points
Called by generated code for Fortran character intrinsics, comparisons, concatenation lowering, reductions, and transformational intrinsics. Descriptor-based APIs integrate with array semantics and scalar expansion.

## Risks
Conformance checks, byte-to-character length shifts, blank padding, and result allocation are easy failure points. Search semantics around empty strings, backward search, and one-based Fortran indices need exact standard behavior. `TOKENIZE` and `SPLIT` have multiple forms and integer-kind outputs, so truncation or allocation mistakes can surface late.

## Test/build signals
Tests should cover all character kinds, scalar/array mixing, empty strings, backward searches, blank padding, non-default integer result kinds, tokenization with empty separators, and accumulator reallocation. No local build or test was run for this research note.
