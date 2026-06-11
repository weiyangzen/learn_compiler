# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-thread-local.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-thread-local.cpp`
Purpose: validates semantic rules for `thread_local` declarations and redeclarations. Important symbols: `S::a/b/c/d`, globals `x/y/z`, and local `thread_local` declarations inside `f()`. Dependencies are storage-duration rules, static data member definitions, and redeclaration consistency checks. Integration role: ensures only variable declarations can use `thread_local`, and that out-of-line definitions match prior thread-local-ness. Study note: the local `extern thread_local int z;` error is about redeclaration type mismatch with the global array, not storage duration alone.
