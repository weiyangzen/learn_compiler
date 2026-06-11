# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-c-linkage.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-c-linkage.cpp`
Purpose: ensures unsafe-buffer diagnostics still trigger inside and across `extern "C"` declarations/definitions. The file tests direct pointer subscripting in C-linkage `foo`, out-of-block definition of `bar`, and member access through a C-linkage struct field. Integration role is ABI-facing: C-linkage should not disable the C++ semantic warning pass. Study note: this is a linkage/regression test rather than a fix-it test.
