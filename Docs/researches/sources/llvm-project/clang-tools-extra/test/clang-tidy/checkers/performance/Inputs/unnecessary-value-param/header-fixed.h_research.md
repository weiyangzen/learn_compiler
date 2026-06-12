# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/performance/Inputs/unnecessary-value-param/header-fixed.h

## Purpose
This header is the expected fixed form for `performance-unnecessary-value-param` header tests. It shows how expensive-by-value parameters should look after applying fix-its.

## Important APIs/Data Structures
The header defines expensive-to-copy `struct ABC` with a copy constructor and a `get` method. It declares `f1` overloads and `f2`; fixed declarations use `const ABC&` for parameters that should not be copied.

## Control Flow
There is no executable flow. The file is a declaration-only comparison artifact.

## Dependencies
The header is standalone and has no includes. It depends only on C++ parsing of references and declarations.

## Integration Points
It integrates with tests that compare generated fixes against a known-good header layout, preserving spacing and line comments around declarations.

## Risks
This file can drift from `header.h` expected fix comments. Any mismatch may make tests misleading or reduce confidence in header fix-it behavior.

## Test/Build Signals
The file has no RUN or CHECK lines. Its signal is that declarations for `f1(int, ABC, ABC)` and `f2(int, ABC)` have been converted to `const ABC&` where expected, while `int f1(int n, ABC v1)` remains unchanged.
