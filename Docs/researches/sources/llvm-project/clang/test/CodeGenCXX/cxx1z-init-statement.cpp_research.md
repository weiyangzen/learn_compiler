# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx1z-init-statement.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1z-init-statement.cpp`
Purpose: tests IR lowering of C++17 init-statements in `if` and `switch`. Important symbols are `f/f1/f2/g/g1/g2` and the `typedef int T`; checks show init objects/temporaries are emitted before the condition/switch expression and scoped correctly. Integration role: simple front-end lowering coverage for a syntax feature that changes local lifetime and statement shape.
