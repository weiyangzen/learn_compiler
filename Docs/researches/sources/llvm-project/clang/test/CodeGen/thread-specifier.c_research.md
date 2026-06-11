# Research: sources/llvm-project/clang/test/CodeGen/thread-specifier.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/thread-specifier.c`
Purpose: covers `__thread` lowering, TLS models, and local/static TLS declarations across multiple triples. Symbols `a`-`j`, local statics `e`/`f`/`a`, and function `c`, `d`, `f` validate emitted `thread_local` globals and TLS model attributes; risk is target-specific TLS model mismatches or unexpected wrapper generation.
