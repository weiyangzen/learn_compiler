# Research: sources/llvm-project/clang/test/PCH/fixed-point-literal.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/fixed-point-literal.c`
Purpose: AST-print regression for fixed-point literals imported from PCH. Important symbols are assignments `sf2 = sf`, `f2 = f`, `la2 = la` and checks that original literal spellings print correctly. Dependencies/integration: fixed-point literal semantic value preservation. Risk/study note: print fidelity matters here.
