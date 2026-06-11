# Research: sources/llvm-project/clang/test/CodeGen/arc/struct-align.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/arc/struct-align.c`
Purpose: verifies ARC struct layout only requires 32-bit alignment for 64-bit fields. Important symbols/config: structs `s1/s2` with `double`/`long long`, and `f1/f2` returning `12`; integration is target ABI layout, not code generation shape. Risks/study notes: small but important because incorrect 64-bit alignment assumptions would change both layout and calling convention.
