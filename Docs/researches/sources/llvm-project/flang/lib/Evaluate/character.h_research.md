# Research: sources/llvm-project/flang/lib/Evaluate/character.h

## Purpose

`character.h` provides `CharacterUtils<KIND>`, a small header-only utility class for compile-time implementation of scalar character intrinsics and character string transformations.

## Important APIs and Data Structures

- `CharacterUtils<KIND>` is parameterized by character kind.
- `Character` aliases `Scalar<Type<TypeCategory::Character, KIND>>`.
- `CHAR()` and `ICHAR()` implement character-code conversion, also serving `ACHAR` and `IACHAR` under the ASCII assumption.
- `ADJUSTL`, `ADJUSTR`, `INDEX`, `SCAN`, `VERIFY`, `LEN_TRIM`, `REPEAT`, `TRIM`, and `Resize` implement intrinsic scalar operations.
- Private `Space()` and `NewLine()` define ASCII space and newline code points for the selected character element type.

## Control Flow

The functions are direct string operations on the scalar character representation. Search intrinsics call the corresponding string find routines and translate from zero-based indices to Fortran one-based results with zero for not found. Adjustment and trimming functions locate first or last non-space characters. `REPEAT()` reserves the target size and appends copies when count and input length are positive.

## Dependencies

The file depends on `flang/Evaluate/type.h` for scalar and type category definitions and `<string>` for character storage. It relies on `CHECK` from included Evaluate/common infrastructure through `type.h` dependencies.

## Integration Points

`fold-character.cpp` calls these helpers when folding character intrinsics. Expression length code and constant construction consume the resulting `Scalar<Character>` values. The ASCII assumption connects front-end folding behavior to target character encoding expectations.

## Risks

The explicit ASCII assumption affects non-ASCII or non-default character encodings, especially for `ACHAR`, `IACHAR`, space, and newline. `ICHAR()` requires length one and asserts through `CHECK`; callers must enforce intrinsic argument rank and length constraints. `REPEAT()` can allocate large strings if callers do not apply an external sanity limit.

## Test and Build Signals

Useful tests include folded `CHAR`, `ICHAR`, adjustment, search, trim, repeat, resize, and newline intrinsics for each supported character kind. Boundary cases include empty strings, all-space strings, not-found search results, repeated zero times, and character-code values outside the valid range.
