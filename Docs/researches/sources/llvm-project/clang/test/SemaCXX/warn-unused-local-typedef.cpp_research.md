# Research: sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef.cpp

Source group: `group-006085-b95e6bbab439`
Grouped report: `Docs/researches/groups/group-006085-b95e6bbab439_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unused-local-typedef.cpp`
Main local typedef/type-alias warning suite. It covers scopes, nested classes, templates, `using`, dependent usage, anonymous structs needing tag-name notes, “sneaky” local types escaping through return type/member pointers, constructor-init names, placement new/delete, and linkage-sensitive heuristics. Study note: several cases exist purely to prove a local typedef can be used after scope exit, so suppressing warnings requires escape analysis.
