# Research: sources/llvm-project/clang/test/CodeGen/alignof.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/alignof.c`
Purpose: sanity test that `__alignof__` on a bitfield-containing struct instance is computed correctly. Important symbols/config: `enum e0`, struct `s0`, global `t1_tmp`, and `f0` expecting `ret i32 4`; integration is layout/alignment calculation for bitfield aggregates. Risks/study notes: tiny file, but it catches accidental ABI/layout shifts around enums inside bitfields.
