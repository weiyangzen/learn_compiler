# Research: sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-user-provided-copy.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deprecated-copy-with-user-provided-copy.cpp`
Purpose: warns when implicit copy constructor generation is deprecated due to a user-provided copy assignment operator. Symbols are `A::operator=` and `foo()`. Integration role: small warning regression test; risk is classification of “user-provided” vs merely declared members.
