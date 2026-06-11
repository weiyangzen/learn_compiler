# Research: sources/llvm-project/clang/test/PCH/dedup_types.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/dedup_types.cpp`
Purpose: smoke test for `__builtin_dedup_pack` in alias templates through PCH, with and without template instantiation during PCH build. Important symbols are alias `TypePackDedup`, `TypeList`, `X<i>`, and `fn1()` instantiations. Dependencies/integration: pack deduplication builtin and alias template substitution. Risk/study note: compile-only, but builtin support is niche.
