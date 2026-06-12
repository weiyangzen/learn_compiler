# Research: sources/llvm-project/flang/include/flang/Evaluate/logical.h

## Purpose
This header defines the compile-time representation of Fortran logical scalar values for different bit widths and representations.

## Important APIs/data structures
`Logical<BITS, IS_LIKE_C>` stores a `Word = Integer<bits>`. `IsLikeC` is true for C-compatible logical representation, including `LOGICAL(KIND=1)`/`C_BOOL`. Canonical true is either integer one for C-like values or all bits set for non-C-like values.

Public APIs include construction from bool, other logical widths, or raw word; `word`, `IsCanonical`, comparison operators for use in STL ordering, `IsTrue`, `NOT`, `AND`, `OR`, `EQV`, and `NEQV`.

## Control flow
Truth evaluation checks nonzero words for C-like representation and bit zero for non-C-like representation. Logical operations operate on the raw word representation, preserving possible noncanonical DATA initialization values.

## Dependencies
The header depends on `integer.h` and fixed-width integer support.

## Integration points
`Logical` is the scalar payload for logical constants. `fold.h` extracts folded logical truth through `IsTrue`. Expression logical operations in `expression.h` and `tools.h` eventually fold to these value operations.

## Risks
Noncanonical logical values can arise from raw DATA initialization; APIs distinguish canonicality but operations may preserve raw bit patterns. Ordering operators are convenience behavior, not Fortran relational semantics.

## Test/build signals
Extern templates cover 8, 16, 32, and 64-bit logicals. Tests should verify C-like and non-C-like truth encodings, raw-word construction, canonical checks, `.NOT.`, `.AND.`, `.OR.`, `.EQV.`, `.NEQV.`, and cross-kind assignment.
