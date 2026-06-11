# Research: sources/llvm-project/clang/test/Modules/crash-typo-correction-visibility.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/crash-typo-correction-visibility.cpp`
Purpose: crash regression for typo correction with hidden module members. Key symbols: `S::member`, overload `f(...)`, erroneous `f(member)`. Role: ensures undeclared-name handling remains stable with module visibility restrictions. Risk: only diagnostic path matters.
