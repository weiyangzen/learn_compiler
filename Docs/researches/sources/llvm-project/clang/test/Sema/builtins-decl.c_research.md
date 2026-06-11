# Research: sources/llvm-project/clang/test/Sema/builtins-decl.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-decl.c`
Purpose: ensure Clang accepts explicit user declarations matching certain builtin names used by mingw-w64 headers. Symbols are x86 CRC32 builtins and `ffs` family declarations, with no diagnostics expected on MinGW 32/64-bit triples. Integration role: guards builtin redeclaration compatibility with system headers. Study note: this is a header-interop regression test, not a semantic usage test.
