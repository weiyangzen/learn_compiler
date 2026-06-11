# Research: sources/llvm-project/clang/test/CodeGenCXX/PR5093-static-member-function.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/PR5093-static-member-function.cpp`
Simple regression ensuring `a->f()` where `f` is static lowers to a direct call to `a::f()` without loading through the object. Good study note: member-access syntax should not imply instance dispatch for static methods.
