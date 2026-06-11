# Research: sources/llvm-project/clang/test/CodeGen/const-unordered-compare.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/const-unordered-compare.c`
- Purpose: ensures unordered floating comparison with NaNs is constant-folded correctly.
- Important symbols/configuration: `nan_ne_check` returns `(__builtin_nanf("") != __builtin_nanf("")) ? 1 : 0`; expected `ret i32 1`.
- Dependencies/integration/risk/study notes: simple constant-folder regression; study note is that `!=` on NaNs is true because unordered compares satisfy inequality.
