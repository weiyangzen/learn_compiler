# Research: sources/llvm-project/clang/test/CodeGenCXX/code-seg1.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg1.cpp`
Focuses on nested-class `code_seg` inheritance from an outer class versus active `#pragma code_seg`, including deeper nesting (`Inner1::Inner2`). `Foo1`..`Foo5` encode the matrix; the risk is segment propagation logic using outer-class metadata when the active pragma should win, or ignoring an inner-class override.
