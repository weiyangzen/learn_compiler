# Research: sources/llvm-project/clang/test/Sema/undefined-internal-basic.c

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/undefined-internal-basic.c`
- Purpose: verifies when use of undefined internal-linkage functions becomes diagnosable in C.
- Important symbols/configuration: `a/b/c/d/no_err`; uses via bare expression, `_Alignof`, `_Generic`, `sizeof`, and `__typeof__`.
- Dependencies/integration: C11 with pedantic errors; comments note one current standards mismatch for `_Generic` non-selected associations.
- Risks/study notes: good study case for “ODR-like” internal linkage rules in C and for which unevaluated contexts still count as use.
