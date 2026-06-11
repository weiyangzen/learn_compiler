# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copy-clause.cpp

Source group: `group-006086-cfdbd628d42e`
Grouped report: `Docs/researches/groups/group-006086-cfdbd628d42e_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-copy-clause.cpp`
Purpose: C++ variant of `copy` clause testing, adding enum members, references, templates, dependent arrays/composite objects, NTTP rules, and instantiation diagnostics. It demonstrates that non-reference NTTPs like `I` are not valid variables, while reference NTTPs are. Integration role: extends copy-clause operand validation into dependent C++ semantics. Risk/study note: keeping operand-form checks separate from constant-expression availability is the main subtlety.
