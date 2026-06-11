# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyin-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copyin-clause.cpp`
Purpose: C++ counterpart for `copyin`, again extending to dependent operands, NTTP references, and template instantiation notes. Valid/invalid operand patterns match the C test, minus the C-only modifier error cases. Integration role: ensures C++ dependent-name handling does not relax OpenACC variable-list rules. Risk/study note: behavior symmetry with `copy` is useful for comparing clause families.
