# Research: sources/llvm-project/clang/test/CIR/CodeGen/cmp.cpp

Source group: `group-005055-acdb83715a52`
Grouped report: `Docs/researches/groups/group-005055-acdb83715a52_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/cmp.cpp`
Purpose: coverage for comparison lowering across signed integers, unsigned integers, floats, pointers, and booleans. Important symbols are the helper functions `c0`, `c0_unsigned`, `c0_float`, `pointer_cmp`, and `bool_cmp`; the file checks CIR `cir.cmp` predicates and corresponding LLVM `icmp`/`fcmp` forms, including bool normalization via `bool_to_int` before ordered comparisons. Dependencies/integration: compares CIR-lowered LLVM with OGCG to pin down predicate choice (`sgt` vs `ugt`, ordered float comparisons, unsigned pointer comparisons). Risks/study notes: bool and pointer cases are the subtle ones, because they encode language-specific canonicalization before comparison rather than direct source-type comparison.
