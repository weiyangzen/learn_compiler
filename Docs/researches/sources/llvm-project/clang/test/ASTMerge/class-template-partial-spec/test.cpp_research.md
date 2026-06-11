# Research: sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/test.cpp

Source group: `group-005033-94d3aa124d8a`
Grouped report: `Docs/researches/groups/group-005033-94d3aa124d8a_research.md`

## `sources/llvm-project/clang/test/ASTMerge/class-template-partial-spec/test.cpp`
Merge harness plus `static_assert`s proving that compatible imported partial specializations remain usable while FileCheck expects precise incompatibility warnings. Study focus is how AST merge diagnoses mismatched instantiated-variable declarations separately from mismatched template definitions.
