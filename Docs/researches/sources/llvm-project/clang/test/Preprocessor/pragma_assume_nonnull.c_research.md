# Research: sources/llvm-project/clang/test/Preprocessor/pragma_assume_nonnull.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/pragma_assume_nonnull.c`
Purpose: tests `#pragma clang assume_nonnull begin/end` in both preprocessor output and semantic nullability analysis. Important constructs are `bar(int * ip)` inside the pragma region and `foo(int * _Nonnull ip)` outside it. Integration role: `-E` must reproduce the pragmas, and `-fsyntax-only -verify` must warn on `bar(0)` and `foo(0)`. Study note: this ties preprocessor state to later semantic attribute inference.
