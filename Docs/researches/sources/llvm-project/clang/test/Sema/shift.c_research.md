# Research: sources/llvm-project/clang/test/Sema/shift.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/shift.c`
Broad shift diagnostic regression suite. It covers negative and oversized counts, sign-bit-setting, shifting negative signed values, implicit conversion effects, unreachable-code suppression, vector shifts and vector-size mismatches, all under `-Wshift-sign-overflow`. This is a central file for both scalar and vector shift warnings/errors.
