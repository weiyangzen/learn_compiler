# Research: sources/llvm-project/clang/test/CodeGenCXX/2011-12-19-init-list-ctor.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2011-12-19-init-list-ctor.cpp`
Checks global array initialization when each element contains a non-trivial member `A` constructed from string literals. The test verifies literal constants plus sequential constructor calls into `arr`; integration role is nontrivial global initialization lowering.
