# Research: sources/llvm-project/clang/test/CodeCompletion/call.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/call.cpp`
C++ overload-ranking and argument-position test spanning regular overloads, brace-init calls, template-dependent calls, and partial argument binding. Key symbols are overloaded `f`, `N::Y`, `X`, and template `foo`; study this for how completion prunes impossible overloads as argument information accumulates.
