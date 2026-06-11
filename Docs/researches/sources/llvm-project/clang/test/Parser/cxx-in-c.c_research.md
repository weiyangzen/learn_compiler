# Research: sources/llvm-project/clang/test/Parser/cxx-in-c.c

Source group: `group-006020-242bef7ac6f4`
Grouped report: `Docs/researches/groups/group-006020-242bef7ac6f4_research.md`

## `sources/llvm-project/clang/test/Parser/cxx-in-c.c`
- Purpose: parser rejection of C++-only constructs in a `.c` test path.
- Key items: `void f0(int x) : {};`, `void f1(int x) try {};`, stray `::;`.
- Role / risks / notes: validates parser diagnostics in C mode when fed C++-like tokens.
