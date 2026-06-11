# Research: sources/llvm-project/clang/test/Sema/builtins-arm64-exclusive.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-arm64-exclusive.c`
Purpose: AArch64/iOS semantic coverage for exclusive/acquire-release builtins where `__int128` is accepted and no `*xd`-only variants are present. `test_ldrex`, `test_strex`, `test_ldaex`, `test_stlex`, and `test_clrex` mirror the ARM32 structure but focus on argument typing, qualifier diagnostics, and arity. Dependencies/config: `-triple arm64-apple-ios7.0` with `-verify`. Study note: compared with the ARM32 file, the notable difference is widened valid element types on arm64; this file is useful for spotting target-specific builtin signature tables.
