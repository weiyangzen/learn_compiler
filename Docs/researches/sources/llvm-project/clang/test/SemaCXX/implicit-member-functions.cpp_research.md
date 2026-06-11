# Research: sources/llvm-project/clang/test/SemaCXX/implicit-member-functions.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/implicit-member-functions.cpp`
Purpose: checks that explicitly defining implicitly declared special members is ill-formed, and that lazy declaration/lookup/instantiation of implicit special members does not recurse incorrectly. Symbols/config: structs `A`-`D`, namespaces `PR6570`, `PR7594`, and `Recursion` with templates `InvokeCopyConstructor`, `pair`, `Line`, `Point`, `Vector`. Dependencies/integration: semantic regression for special-member generation and overload resolution during lazy declaration. Risks/study: the recursive template scenarios are subtle and mainly guard against declaring a copy constructor too early or too late.
