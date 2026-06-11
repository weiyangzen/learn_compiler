# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyout-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyout-clause.cpp`
Purpose: C++ version of `copyout` operand validation for dependent arrays/composites and NTTP behavior. It mirrors the `copy`/`copyin` template patterns. Integration role: keeps clause semantics consistent across language modes. Risk/study note: good comparison point for whether regressions are C-only parser issues or shared Sema logic.
