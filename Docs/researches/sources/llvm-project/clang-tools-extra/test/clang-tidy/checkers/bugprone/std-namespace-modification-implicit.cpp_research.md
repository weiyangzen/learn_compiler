# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/std-namespace-modification-implicit.cpp

## Purpose
This compact fixture exercises `bugprone-std-namespace-modification` when compiler-generated implicit declarations in `std` exist under `-system-headers`. A `new int` expression forces implicit `std::align_val_t` handling, and a later explicit `int x` declaration is the real warning case.

## Important APIs/Data Structures
The file contains an empty `namespace std {}`, global `void *implicit_decl_test = new int`, and a later `namespace std { int x; }` block with expected warning and note.

## Control Flow
There is no runtime control flow. The test is declaration driven: clang parses namespace-affecting declarations and FileCheck verifies whether the checker treats them as modifications of a reserved namespace.

## Dependencies
The fixture depends on `%check_clang_tidy`, C++17-or-later parsing when configured by the RUN line, and the same checker behavior validated more extensively in `std-namespace-modification.cpp`.

## Integration Points
It integrates with the namespace modification checker's handling of implicit standard-library declarations, `-system-headers`, aligned allocation support, and diagnostic placement for explicit user modifications after implicit declarations.

## Risks
Small namespace fixtures are sensitive to source-location changes. A checker that requires only explicit namespace blocks could miss this case, while a checker that ignores allowed specializations could over-warn.

## Test/Build Signals
Passing means implicit standard-namespace modifications are still diagnosed with stable warning text and without requiring unrelated project headers.
