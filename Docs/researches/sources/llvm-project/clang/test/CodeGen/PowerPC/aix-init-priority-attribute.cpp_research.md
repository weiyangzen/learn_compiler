# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-init-priority-attribute.cpp

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-init-priority-attribute.cpp`
Purpose: C++ AIX test for `init_priority` grouping of global constructors and paired destructors; important symbols are `test` objects `t1`..`t5`, generated `_GLOBAL__I_...` and `_GLOBAL__a_...` functions, and expected `llvm.global_ctors/dtors` ordering by priority `150/200/300/65535`; integration role is preserving AIX global-init orchestration for multiple priorities; risk/study note: it also checks coalescing multiple vars with the same priority into one helper.
