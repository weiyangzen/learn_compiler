# Research: sources/llvm-project/clang/test/Sema/anonymous-struct-union.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/anonymous-struct-union.c`
Large semantic test for anonymous struct/union behavior. It covers member injection, qualifier propagation, redeclarations and duplicate members, scope of anonymous top-level declarations, parsing recovery, deprecated members, and non-anonymous compound literals/typedefs. This file is central for anonymous aggregate semantics; risk is high because it mixes lookup, parsing, and diagnostics.
