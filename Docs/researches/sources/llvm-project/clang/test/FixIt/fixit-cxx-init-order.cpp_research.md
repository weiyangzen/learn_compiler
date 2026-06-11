# Research: sources/llvm-project/clang/test/FixIt/fixit-cxx-init-order.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-cxx-init-order.cpp`
Behavioral fix-it test for constructor initializer reordering. It uses `-Wreorder-ctor` / `-fixit-recompile` to ensure initializer lists are rewritten to match field/base declaration order in both a class and a derived class. Risk: multiple coordinated edits are required, so this test is important even without parseable fix-it checks.
