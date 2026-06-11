# Research: sources/llvm-project/clang/test/Interpreter/sanity.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Interpreter/sanity.c`
Purpose: sanity test that cc1 AST-dump options still work through `clang-repl`. Important symbols: `TestVar`, `TestFunc`, and `ast-dump-filter Test`. Integration: validates REPL command-line forwarding to AST dumping. Risk/study: diagnostics/output-format sensitive, not runtime-centric.
