# Research: sources/llvm-project/clang/test/DebugInfo/CXX/template-partial-specialization.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/template-partial-specialization.cpp`
Checks debug naming and template-parameter emission for a partial specialization `__pointer_type1<_Tp,_Dp,false>` referenced through `__pointer_type2` and `unique_ptr`. The key risk is losing the boolean non-type argument or misnaming the specialized form.
