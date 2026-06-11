# Research: sources/llvm-project/clang/test/PCH/implicitly-deleted.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/implicitly-deleted.cpp`
Purpose: smoke test that a PCH containing templates which eventually select implicitly deleted copy constructors still loads successfully. Important symbols are `move_only`, `sb`, templates `make`, `doit`, `later`, and `fn1()` calling `later<sb>()`. Dependencies/integration: implicit deletion analysis in template instantiation. Risk/study note: no diagnostics expected; previous failures were internal.
