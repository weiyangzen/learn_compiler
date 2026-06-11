# Research: sources/llvm-project/clang/test/SemaCXX/static-cast-complete-type.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/static-cast-complete-type.cpp`
Purpose: narrow regression test that `static_cast` to a class type requires completeness. Important symbols: template `S<T>` with converting constructor and forward-declared `struct T`. Dependencies/integration: pure Sema check via `-verify`; confirms valid value construction for complete targets and rejects `(void)static_cast<T>(10)` with a forward-declared destination. Risks/study notes: small but important guard against accidentally deferring completeness checks too far.
