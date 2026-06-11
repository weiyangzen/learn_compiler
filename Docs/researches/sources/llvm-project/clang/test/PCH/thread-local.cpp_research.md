# Research: sources/llvm-project/clang/test/PCH/thread-local.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/thread-local.cpp`
Purpose: tests mismatched thread-local storage qualifiers across PCH use. The header phase declares `a` as `thread_local`, `b` as `_Thread_local`, and `c` as non-thread-local; the use phase redeclares them with incompatible storage-duration forms and expects specific diagnostics. Integration role is TLS specifier semantic equivalence/inequivalence after serialization.
