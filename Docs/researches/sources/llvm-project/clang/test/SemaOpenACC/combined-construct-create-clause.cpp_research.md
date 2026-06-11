# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-create-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-create-clause.cpp`
Purpose: C++ counterpart of the `create` semantic test, adding dependent variables, NTTP restrictions, and template instantiation notes. Valid cases include arrays, composite variables, composite members, and pointer subarrays. Integration role: ensures C++ templates preserve the same OpenACC variable-list rules as C. Risk/study note: this and the `copy*` C++ files form a reusable pattern for understanding OpenACC data-clause operand checking.
