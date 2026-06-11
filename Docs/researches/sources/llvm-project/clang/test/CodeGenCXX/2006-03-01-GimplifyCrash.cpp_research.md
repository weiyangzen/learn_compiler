# Research: sources/llvm-project/clang/test/CodeGenCXX/2006-03-01-GimplifyCrash.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2006-03-01-GimplifyCrash.cpp`
Old crash reproducer for accessing a field through an uninitialized pointer to a polymorphic type. The important part is that Clang codegen tolerates the expression; it is not a correctness test.
