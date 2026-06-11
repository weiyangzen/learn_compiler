# Research: sources/llvm-project/clang/test/SemaTemplate/stack-exhaustion.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/stack-exhaustion.cpp`
Stress tests graceful handling of near-stack exhaustion in three recursion patterns: inheritance plus recursive `decltype`, recursive operator insertion via `decltype(declval<ostream&>() << declval<T&>())`, and recursion in template parameter types. Dependencies include `thread_support`, unsupported NetBSD/ASan, and optional new constant interpreter. Integration role is robustness rather than pure semantics; risk is platform/build-configuration sensitivity.
