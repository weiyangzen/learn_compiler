# Research: sources/llvm-project/flang/include/flang/Parser/char-set.h

## Purpose
`char-set.h` defines `Fortran::parser::SetOfChars`, a constexpr-friendly set representation for characters valid in Fortran source outside character literals.

## Important APIs/data structures
`SetOfChars` stores a `std::uint64_t` bit mask. Constructors accept a character or fixed character array. Public APIs include `empty`, `Has`, `Union`, `Intersection`, `Difference`, and `ToString`.

## Control flow
Characters are normalized into a 6-bit DECSIX-like encoding: newline maps to `^`, control/DEL/8-bit characters map to `?`, and lowercase letters map to uppercase. Set operations are simple bitwise operations on the mask.

## Dependencies
It depends on integer types and strings.

## Integration points
Parser tokenization and grammar utilities can use these sets as compile-time constants for fast character membership checks.

## Risks
Case is intentionally lost, so this structure is unsuitable for contexts where case distinctions matter. Non-ASCII/control normalization means diagnostic or preprocessing uses must understand that several inputs collapse into `?`.

## Test/build signals
Tests should cover membership, case folding, newline/control normalization, union/intersection/difference, empty sets, and string rendering.
