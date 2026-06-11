# Research: sources/llvm-project/clang/test/Sema/atomic-requires-library-error.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/atomic-requires-library-error.c`
Purpose: ensures unsupported large-struct C11 atomic load/store operations diagnose as requiring runtime support on a target without it. Important symbols are `struct foo/bar`, globals `bigAtomic`, `smallThing`, `bigThing`, and functions `structAtomicStore` / `structAtomicLoad`. Dependency is `i686-apple-darwin9` target capability. Integration role: front-end gate preventing generation of unsupported library calls for oversized atomic aggregates. Risk/study note: GNU `__atomic_*` on plain structs is still accepted here; only the C11 atomic object path is rejected.
