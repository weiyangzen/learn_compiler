# Research: sources/llvm-project/clang/test/Index/c-index-pch.c

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/c-index-pch.c`
PCH round-trip smoke test: build a PCH from `c-index-pch.h`, include it into an AST, then confirm both PCH declarations and local declarations (`wibble`, `wonka`) load. Integration role is ensuring libclang TU loading preserves PCH content.
