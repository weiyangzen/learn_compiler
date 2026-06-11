# Research: sources/llvm-project/clang/test/CodeGenCXX/decl-ref-inheritance.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/decl-ref-inheritance.cpp`
Purpose: tests member access codegen through dependent base classes and qualified member references. Important symbols are `baz::get`, `k<f>::l`, and `Subclass<Base>::func`; checks assert GEPs are formed directly against the inherited base layout. Risk: dependent-base lookup must still produce the right base subobject offset in IR.
