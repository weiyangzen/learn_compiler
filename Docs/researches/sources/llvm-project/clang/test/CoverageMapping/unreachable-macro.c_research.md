# Research: sources/llvm-project/clang/test/CoverageMapping/unreachable-macro.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/unreachable-macro.c`
Purpose: ensures macros following unreachable code still get sane zero-count expansion regions and do not crash the mapper. Key symbol is `WHILE` used after an early `return`; integration is unreachable-region handling during macro expansion mapping. Risk: even dead macro bodies still produce internal branch/file entries, so zeroed counter propagation is what matters.
