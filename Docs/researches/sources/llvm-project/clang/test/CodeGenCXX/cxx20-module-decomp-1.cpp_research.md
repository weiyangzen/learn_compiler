# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-decomp-1.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-decomp-1.cpp`
Purpose: tests mangling/linkage of exported and non-exported structured bindings in a named module. Important symbols are module `Foo`, `ary`, exported binding `[a, b]`, namespace `N` bindings, and the static used binding `[e, f]`; checks assert module-aware symbol names. Risk: module linkage categories and mangling policy changes will break this quickly.
