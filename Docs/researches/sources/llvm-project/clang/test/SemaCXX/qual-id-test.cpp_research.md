# Research: sources/llvm-project/clang/test/SemaCXX/qual-id-test.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/qual-id-test.cpp`
Covers qualified-id lookup in member access expressions, including base qualification, `operator->`, template instantiation, and scope ambiguities across C++98/C++11 modes. Important symbols are `A::sub`, `A::B::base`, `fun`–`fun6`, and the later PR cases around qualified typedef redeclaration and invalid static-member use. Integration role is Sema lookup and diagnostic quality for qualified member access; main risk is standard-version sensitivity, explicitly tracked with conditional expected notes in pre-C++11 mode.
