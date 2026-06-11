# Research: sources/llvm-project/clang/test/Layout/aix-type-align-and-pack-attr.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-type-align-and-pack-attr.cpp`
Purpose: IR test for combinations of `aligned` and `packed` attributes on AIX record types and containing records. Important symbols: namespaces `test1`..`test5`, structs `S`/`SS`, globals `s`. Integration: confirms final global alignment in IR matches attribute precedence. Risk/study: `packed` is what allows lowering below natural alignment.
