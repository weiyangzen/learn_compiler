# Research: sources/llvm-project/clang/test/SemaCXX/cxx11-thread-local-print.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx11-thread-local-print.cpp`
Purpose: printer golden test for GNU `__thread`, C11 `_Thread_local`, and C++11 `thread_local`. Important symbols are three globals plus a block-scope `thread_local`. Dependencies are `-ast-print` and storage-duration spelling preservation. Integration role: ensures pretty-print output reflects the original storage-class form where relevant. Study note: small, but useful for tooling that round-trips declarations.
