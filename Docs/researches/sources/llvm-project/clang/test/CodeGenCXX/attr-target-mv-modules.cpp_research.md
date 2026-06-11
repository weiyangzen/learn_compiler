# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-modules.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-target-mv-modules.cpp`
- Purpose: regression test for MV declarations imported from multiple Clang modules, ensuring the resolver does not accumulate duplicate target entries.
- Important symbols/config: modules `A` and `B` both declare `f()` with `default` and `sse4.2`; after importing both, `g()` calls `f()`. Negative checks require resolver returns for each target only once.
- Dependencies/integration: Clang modules merge declarations before MV family construction.
- Risks: this protects against duplicate resolver branches from repeated declarations across module boundaries. Good study note: MV family dedup must work at module-import merge time.
