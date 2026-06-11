# Research: sources/llvm-project/clang/test/CodeGen/PR2743-reference-missing-static.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PR2743-reference-missing-static.c`
Purpose: exercises codegen when declarations and linkage attributes are inconsistent or incomplete; key symbols are `static void e0`, `inline void e1`, weak `e2`, and callers `f0/f1/f2`; integration role is that CodeGen should still lower references even if Sema might eventually reject some patterns; risk/study note: the file explicitly documents that future stricter semantic rejection may reduce its usefulness.
