# Research: sources/llvm-project/clang/test/Sema/attr-enforce-tcb.cpp

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-enforce-tcb.cpp`
Purpose: C++-specific TCB coverage for methods and templates/specializations. Important symbols are class `C::foo`, template `foo_never_instantiated`, specialized `foo_specialized<int>`, and `foo_specialization_in_tcb` variants. Integration role: ensures TCB diagnostics interact correctly with templates, explicit specializations, and member functions, not just plain C functions. Risk/study note: comments question whether per-method TCB isolation is the right long-term model.
