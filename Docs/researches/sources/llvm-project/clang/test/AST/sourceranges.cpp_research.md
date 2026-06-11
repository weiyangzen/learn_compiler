# Research: sources/llvm-project/clang/test/AST/sourceranges.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/AST/sourceranges.cpp`
Broad AST source-range regression covering `new`, constructors, destructor member expressions, attributed declarations/statements, initializer-list temporaries, in-class initializers, delegating constructor init, and C++17-only cases. It is valuable as a “surface contract” file for source ranges and node kinds, but high-risk for churn because it checks many independent language features in one place.
