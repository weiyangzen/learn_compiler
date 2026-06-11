# Research: sources/llvm-project/clang/test/Analysis/nonreturn-destructors-cfg-output.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/nonreturn-destructors-cfg-output.cpp`
Purpose: CFG dump regression for `[[noreturn]]` destructors, especially scope-backpatching around forward/backward gotos. Important configuration enables rich constructors, implicit dtors, lifetimes, and scopes; key symbol is `A::~A()` marked `[[noreturn]]`. Integration role is verifying that CFG blocks gain `NORETURN` classification and scope/lifetime events are placed correctly even when gotos cross scopes.
