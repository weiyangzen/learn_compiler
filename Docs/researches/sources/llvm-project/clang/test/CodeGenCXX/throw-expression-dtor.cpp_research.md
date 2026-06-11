# Research: sources/llvm-project/clang/test/CodeGenCXX/throw-expression-dtor.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/throw-expression-dtor.cpp`
Very small regression ensuring `throw *this;` from `B::ice_throw()` compiles in the presence of a base destructor. Its purpose is stability around copy/throw codegen, not detailed IR shape.
