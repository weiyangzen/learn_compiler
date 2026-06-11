# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-template.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-template.cpp`
Assembly-level regression ensuring template constructors/destructors for nested templates are emitted when needed by `new`/`delete`. Key templates are `B`, `List`, `Node`, and `BinomialNode`; the risk is leaving required specialized ctor/dtor symbols undefined.
