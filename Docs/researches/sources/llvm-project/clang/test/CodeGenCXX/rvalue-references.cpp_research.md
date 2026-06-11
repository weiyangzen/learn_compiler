# Research: sources/llvm-project/clang/test/CodeGenCXX/rvalue-references.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rvalue-references.cpp`
Exercises rvalue-reference CodeGen for base-subobject casts, lvalue/xvalue/prvalue `int&&` returns, move construction, copy elision, and member initialization from a moved scalar. The key symbols are `getA`, `f0`/`f1`/`f2`, `test_move_return`, and `test1::B::B`; risk centers on materialized temporaries and whether moves vs direct construction happen on the correct path.
