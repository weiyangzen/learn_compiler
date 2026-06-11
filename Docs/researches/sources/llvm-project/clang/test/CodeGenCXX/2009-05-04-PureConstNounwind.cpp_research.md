# Research: sources/llvm-project/clang/test/CodeGenCXX/2009-05-04-PureConstNounwind.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2009-05-04-PureConstNounwind.cpp`
Attribute propagation test for `const`/`pure` functions in C++ under exceptions, checking both function declarations and call-site attributes (`nounwind`, `willreturn`, `memory(none/read)`). Integration role is semantic-to-IR attribute lowering.
