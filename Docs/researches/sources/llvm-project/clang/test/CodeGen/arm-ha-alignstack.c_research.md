# Research: sources/llvm-project/clang/test/CodeGen/arm-ha-alignstack.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-ha-alignstack.c`
Purpose: verifies passing homogeneous aggregates that carry larger source alignment than the normal VFP register ABI. Structures `S1`, `S2`, `D1`, and `D2` check that hard-float lowering may require `alignstack(8)` even when source alignment is 16 or 32, while soft-float versions are coerced to integer arrays. Risk is stack-slot alignment regressions for over-aligned HFAs.
