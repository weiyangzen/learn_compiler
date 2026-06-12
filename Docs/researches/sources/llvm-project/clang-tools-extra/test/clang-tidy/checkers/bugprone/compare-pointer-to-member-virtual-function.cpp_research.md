# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/compare-pointer-to-member-virtual-function.cpp

## Purpose
This file tests warnings for comparing pointers to member virtual functions with non-null member-function pointers, which is unspecified behavior.

## Important APIs/Data Structures
Struct `A` defines non-virtual `f1`, `f2`, virtual `f3`, `f4`, and `g1(int)`. Type aliases `B` and `C` plus derived `A1` verify alias and inheritance cases. A global `Result` stores comparison outcomes.

## Control Flow
Functions compare direct member pointers, variables holding member pointers, references to those variables, typedef-qualified names, aliases, and inherited member names. Null comparisons are no-warning controls.

## Dependencies
The test is standalone C++ and depends on `%check_clang_tidy`.

## Integration Points
It exercises member-pointer type resolution, virtual member discovery, alias/typedef record names, inheritance lookup, and diagnostic notes for potential virtual declarations.

## Risks
The checker must avoid warning for non-virtual member pointer comparisons and for comparisons to `nullptr`. Variable-based comparisons are prone to false negatives because the declaration may not explicitly name a virtual target.

## Test/Build Signals
The `RUN` line invokes `%check_clang_tidy %s bugprone-compare-pointer-to-member-virtual-function %t`; expected warnings include notes pointing to virtual member candidates.
