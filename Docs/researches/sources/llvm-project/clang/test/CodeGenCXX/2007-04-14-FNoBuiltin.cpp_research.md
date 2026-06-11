# Research: sources/llvm-project/clang/test/CodeGenCXX/2007-04-14-FNoBuiltin.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-14-FNoBuiltin.cpp`
Confirms `-fno-builtin` stops builtin folding of `printf` in C++. The only signal is that the IR still contains a normal `printf` call.
